# bmcweb: non-blocking password checks with per-source rate limiting

Author: Prithvi Pai

Other contributors: None

Created: December 18, 2026

## Problem Description

bmcweb runs on a single thread and checks passwords synchronously on it, and PAM
waits one to three seconds after a wrong password before returning. For that
whole wait bmcweb runs nothing else: no other request is read, parsed or
answered. Any client that can reach the BMC's web port and send a wrong password
can therefore stop the web server for every other client, without holding any
credential. The goal of this design is that a failed password check never stops
bmcweb's thread, that a source which keeps failing is slowed down without
affecting other sources, and that checks arriving on a host interface are not
held up by checks arriving from the network. Changing PAM's lockout policy,
bounding guessing across many source addresses, and rate limiting requests that
check no password are not goals.

## Background and References

bmcweb is built with `BOOST_ASIO_DISABLE_THREADS`
([`meson.build`](https://github.com/openbmc/bmcweb/blob/master/meson.build)), so
one thread runs the event loop and every handler.
[`authentication.hpp`](https://github.com/openbmc/bmcweb/blob/master/include/authentication.hpp)
calls `pamAuthenticateUser()` directly in `performBasicAuth()`, and
[`redfish_sessions.hpp`](https://github.com/openbmc/bmcweb/blob/master/redfish-core/lib/redfish_sessions.hpp)
and
[`login_routes.hpp`](https://github.com/openbmc/bmcweb/blob/master/features/webui_login/login_routes.hpp)
call it on the session-creation and login paths. `pam_authenticate()` is a
blocking call, so the thread is inside PAM until it returns.

After a failed authentication
[Linux-PAM](https://github.com/linux-pam/linux-pam) sleeps for a randomised
delay, by default about two seconds, implemented inside `pam_authenticate()`. An
application can disable this by installing a null delay function with
`pam_set_item(PAM_FAIL_DELAY, ...)` and taking responsibility for the delay
itself; bmcweb does not, so PAM performs the sleep on bmcweb's only thread.
OpenSSH takes the opposite approach and does its own timing, in
`auth_failure_delay()` and `ensure_minimum_time_since()`
([openssh-portable `auth2.c`](https://github.com/openssh/openssh-portable/blob/master/auth2.c)).
The behaviour of PAM's fail delay is described in "pam_fail_delay - request
delay on failure"
([`pam_fail_delay(3)`](https://man7.org/linux/man-pages/man3/pam_fail_delay.3.html)).

HTTP Basic authentication sends the password with every request, so every Basic
request runs a PAM check. A client that keeps retrying a stale password
therefore produces a fresh multi-second stall per request rather than one per
session.

The cost matters for the host as well as for remote clients. The Redfish Host
Interface work under the
[`bootstrap_account` topic](https://gerrit.openbmc.org/q/topic:%22bootstrap_account%22)
lets host firmware obtain credentials over IPMI and then use Redfish over an
internal interface, and
["Restrict bootStrap accounts to specific sockets"](https://gerrit.openbmc.org/c/openbmc/bmcweb/+/82855)
adds `additional-auth=bootstrapedauth` so those accounts are accepted only on
sockets created from `additional-ports` and bound with
`additional-bind-to-device`. Those options are already in
[`meson.options`](https://github.com/openbmc/bmcweb/blob/master/meson.options).
Host firmware reaching Redfish this way competes for the same single thread as
the external network, so a flood of wrong passwords from the network can stall
host firmware that holds perfectly valid bootstrap credentials. Boot-time work
driven over the host interface can fail as a result.

On an AST2600-class BMC a successful local Basic authentication costs roughly
0.16 s of wall time, most of it waiting on pam_unix's `unix_chkpwd` helper
process; the fail delay of one to three seconds dominates everything else. These
figures are from local accounts only. A PAM or NSS module that queries another
machine, such as LDAP, can block the thread far longer and is a stronger case
for the same change.

Two earlier attempts exist upstream and were abandoned:
["WIP: Move pam into its own daemon"](https://gerrit.openbmc.org/c/openbmc/bmcweb/+/65401)
and
["bmcweb: rate limit password auth failures"](https://gerrit.openbmc.org/c/openbmc/bmcweb/+/31841).

Today one wrong password freezes bmcweb for everyone:

```ascii
 Client with             bmcweb              Other client       Admin
 wrong password          (one thread)
      |                       |                     |              |
      |--- wrong password --->|                     |              |
      |                       | PAM sleeps 1-3 s    |              |
      |                       | nothing else runs   |              |
      |                       |<----- request ------| (waits)      |
      |                       |<----------------------- request ---| (waits)
      |<-------- 401 ---------|                     |              |
      |--- same password ---->| and again           |              |
```

## Requirements

1. A failed password check must not stop bmcweb from serving other clients.
2. Clients that already hold a session must not be delayed by clients that are
   failing authentication.
3. A source that repeatedly fails for a user name must get fewer checks for that
   user name over time, without affecting other sources.
4. A correct password from another source must still succeed while a source is
   being slowed down.
5. A password check arriving on a host-interface socket must not wait behind
   more than one network check already in progress.
6. A client must never be told its password is wrong when it was not. Refusals
   caused by rate limiting must be distinguishable from authentication failures.
7. Memory and thread use must be bounded by fixed limits that need no
   per-platform tuning.
8. Lockout policy stays with PAM. This design must not replace, weaken or
   duplicate `pam_faillock`.

The scope is bmcweb only. No new D-Bus interface, no new daemon and no new
configuration option are required.

## Proposed Design

Three changes together, none of which is sufficient alone:

**1. Move PAM off the event-loop thread.** bmcweb gains one worker thread that
performs every PAM call. The main thread posts a check to the worker and returns
to the event loop immediately. bmcweb installs a null `PAM_FAIL_DELAY` handler
so PAM no longer sleeps, and instead arms its own asio timer for a randomised
one-to-three-second delay before sending the 401. The delay that slows down
guessing is preserved; what is removed is its effect on everything else. One
worker, not a pool, keeps PAM calls serialised: password changes inside bmcweb
then never contend for the password-file lock, and thread pools are discouraged
in OpenBMC.

```ascii
Bad client       Main thread         Worker        Basic client  Session client
     |                |                 |                |              |
     |--- wrong pw -->|                 |                |              |
     |                |--- check ------>|                |              |
     |                |                 | PAM ~0.16 s    |              |
     |                |<--------- correct pw ------------|              |
     |                | queued          |                |              |
     |                |<------------------ token request ---------------|
     |                |------------------ answered at once ------------>|
     |                |<--- wrong ------|                |              |
     |                | arm timer       |                |              |
     |                |--- check ------>|                |              |
     |                |<--- correct ----|                |              |
     |                |----------- response ------------>|              |
     |<---- 401 ------| timer fires     |                |              |
```

Because asio is built without thread support, the worker must not post back into
the event loop directly. It signals completion through an eventfd that the main
thread watches as an asio descriptor, and the main thread picks up the result.

**2. Per-source rate limiting.** A source here is an IPv4 address or an IPv6 /64
prefix, and for a link-local address the /64 together with the device. bmcweb
keeps a small table of notes keyed by (source, PAM service, user name), storing
a keyed hash of the service and the lower-cased user name rather than the name
itself. After a failure for that key, further checks for the same key are
refused without running PAM until a wait expires; the wait escalates over
successive failures and expires on its own. At most one check per key is in
flight, so parallel Basic requests from one client are checked one after another
instead of multiplying the cost. A refusal is answered `429` with `Retry-After`,
never `401`, so a rate-limited client is never told its password was wrong. The
table is bounded, with the oldest note replaced when it is full, and every entry
expires on time alone, so there is no file watching and no unbounded growth.

**3. Serve host-interface checks first.** A connection already knows which
listening socket accepted it, and the `additional-ports` options let a
deployment dedicate a socket to the host interface and bind it to a device.
bmcweb classifies each check by its accepting socket and the worker takes
host-interface checks ahead of network checks, each in arrival order. A network
flood therefore delays a host check by at most the single network check already
running, roughly 0.16 s, rather than by the whole backlog. Where no additional
socket is configured, every check uses the network queue and behaviour is
unchanged.

`pam_faillock` continues to count failures per user name and to lock accounts
exactly as configured. This design slows an attacker down per source; it does
not decide policy.

### Known limits

Guessing spread across many sources is bounded only by the worker's throughput,
which is higher than today's accidental limit of roughly one check every two
seconds. That accidental limit is a side effect of the freeze this design
removes, so the change improves availability while making distributed guessing
cheaper in wall-clock terms; `pam_faillock` remains the control for that, and a
global failure budget is listed below as an alternative if reviewers judge it
necessary.

A client on the external network can still cause an account to be locked by
`pam_faillock`, because faillock counts per user name across all sources. This
is true today. Host firmware should use its own bootstrap account rather than a
shared one so that a locked administrator account does not block the host.

A source sharing an IPv6 /64 with an attacker is slowed down with it.

## Alternatives Considered

**Run PAM in a separate daemon.**
["WIP: Move pam into its own daemon"](https://gerrit.openbmc.org/c/openbmc/bmcweb/+/65401)
proposed this and was abandoned.

- It does remove the blocking call from bmcweb.
- It adds a process, and an IPC surface carrying plaintext passwords.
- It adds a second thing to start, supervise and version.
- All of that solves a problem that one thread inside bmcweb solves.

**Rate limit alone, with PAM still inline.**
["bmcweb: rate limit password auth failures"](https://gerrit.openbmc.org/c/openbmc/bmcweb/+/31841)
proposed rate limiting failures and was abandoned.

- Rate limiting reduces how often the stall happens but does not remove it.
- The first failure from each new source still freezes the whole server, so a
  distributed flood is undiminished.
- It is necessary but not sufficient, which is why it appears here as part two
  rather than as the whole design.

**No thread at all.**

- bmcweb's
  [DEVELOPING.md](https://github.com/openbmc/bmcweb/blob/master/DEVELOPING.md)
  says threads should be avoided where possible in favour of asynchronous tasks
  within boost::asio, and this design does add one.
- PAM offers no asynchronous interface:
  [`pam_authenticate(3)`](https://man7.org/linux/man-pages/man3/pam_authenticate.3.html)
  blocks by contract, so there is no boost::asio operation to wait on.
- There is therefore no way to keep the call on the event-loop thread without
  blocking it. One worker is the smallest departure from the guideline that
  solves the problem.

**A thread pool for PAM.**

- More workers would let several checks run at once.
- PAM password changes contend on the password-file lock
  ([`lckpwdf(3)`](https://man7.org/linux/man-pages/man3/lckpwdf.3.html)).
- More threads are a larger departure from the guideline above for no gain.
- One worker is enough because the fail delay, the part that actually blocked,
  no longer occupies the worker at all.

**Firewall or `iptables`-based blocking.**

- It cannot see inside TLS, so it cannot distinguish a failing login from a
  successful one.
- Typical BMC kernels are built without the
  [netfilter](https://www.netfilter.org/) modules needed for rate limiting, such
  as `xt_hashlimit` and `xt_recent`.
- It cannot express "slow this source for this account only".

**A global failure budget** bounding total failures per unit time across all
sources.

- It would address distributed guessing.
- It lets an attacker deny service to everyone by exhausting the budget, which
  reintroduces the problem this design exists to remove.

**Rejecting Basic authentication entirely** in favour of sessions.

- It would remove the per-request PAM cost.
- Basic authentication is required by the
  [Redfish Specification (DSP0266)](https://www.dmtf.org/standards/redfish) and
  is widely used by existing clients.

## Impacts

API impact:

- No D-Bus interface, Redfish schema or configuration option is added or
  changed.
- One change is visible to clients: a rate-limited client receives `429` with
  `Retry-After` where today it would eventually receive `401`.

Security impact:

- An unauthenticated remote client can no longer deny service to the BMC's web
  interface by sending wrong passwords.
- Guessing from a single source is slowed by the per-source backoff.
- Guessing spread across many sources becomes faster than today, because the
  freeze that limited it is gone. `pam_faillock` remains the control for that,
  and [Known limits](#known-limits) describes it.
- Passwords stay in bmcweb's address space and are not written to a socket or
  another process.
- The notes table stores keyed hashes rather than user names.

Performance impact:

- A successful authentication costs the same PAM work as today, moved to another
  thread, plus one eventfd wakeup.
- The event loop stops being blocked for one to three seconds per failed check,
  which is what limits throughput under authentication load today.
- The new resources are one thread and a fixed-size table.

Documentation impact:

- bmcweb's documentation gains the `429` response and the behaviour of checks
  arriving on a host-interface socket.

Developer impact:

- PAM, `getpw*`, `getsp*` and `crypt` may be called only from the worker thread.
  This is a new rule for contributors to a code base that has been
  single-threaded throughout.

Upgradability impact:

- A system with no additional ports configured behaves as it does today, except
  that it no longer freezes.
- No migration, configuration change or data conversion is needed.

### Organizational

The following repository is expected to be modified to implement this design:

- `bmcweb`

## Testing

### Unit Testing

Tests use GTest, as bmcweb's existing tests do, and cover the rate-limiting
table directly:

- The wait for a key escalates over successive failures for that key.
- A failure for one source does not change the wait for another source.
- A failure for one user name does not change the wait for another user name on
  the same source.
- A note expires on time alone, with no external event.
- When the table is full, the oldest note is replaced and the table does not
  grow.
- A rate-limited request is answered `429`, never `401`, so a refusal is never
  reported as an authentication failure.
- A check that cannot run because PAM failed to start is answered `503` and is
  not counted as a failure.

### Integration Testing

Integration tests run on a BMC and cover the behaviour the design exists for. A
flood is one client sending a wrong password continuously.

- During a flood, a client holding a valid session keeps receiving responses,
  and the added latency is measured.
- During a flood, a client with a correct password on another source can still
  log in, and the added latency is measured.
- During a flood on the network port, a Redfish request arriving on a
  host-interface socket is timed to confirm it waits for at most one in-progress
  network check.
- The `401` for a wrong password arrives one to three seconds after the request,
  confirming the delay is produced by bmcweb's timer and not inside PAM on the
  worker.
- The cost of a PAM check is measured for a known user, an unknown user and a
  locked user. The design's latency claims depend on these figures, and the
  worker's watchdog threshold is set from the longest measurement.
- Behaviour is unchanged on a system with no additional port configured.
