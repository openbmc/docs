# Host Console Log Download

Author: Prithvi Pai

Created: October 2, 2026

## Problem Description

Host console output is the record of what host firmware and the operating system
printed, and it is what gets examined when a host fails to boot, hangs or
panics. The BMC retains that output across the failure, so it can be read from
the BMC when the host itself cannot be reached.

bmcweb exposes that output through the Redfish `HostLogger` log service as a
collection of entries, one per line of console text. Retrieving a complete
history that way is one resource per line: it costs many requests, returns
several times the underlying bytes once each line is wrapped in a Redfish
envelope, and leaves the client to reassemble the lines before the result can be
read with the tools normally used on a console log.

There is no way to download the console log files themselves. This design adds
one. It defines a single archive, holding the retained console logs, served in
one request.

## Background and References

[obmc-console](https://github.com/openbmc/obmc-console) writes each console's
output to the file named by that console's `logfile` configuration key, and
optionally a timestamped copy named by `logfile-timestamped`, keeping one
rotated copy of each. A console that names neither falls back to obmc-console's
own default, `/var/log/obmc-console.log`.

Today these files are kept as flat files directly in `/var/log`, alongside
whatever else is written there. There is no directory that holds console logs
and nothing else, so no part of the system can point at console logs as a set
without knowing how the individual files were named.

This design gives them one. `/var/log/obmc-console` becomes the directory
console logs are kept in, and the archive is that directory. bmcweb already
treats a directory this way for the `HostLogger` entry collection, which reads
whatever a single configured folder contains.

The
[LogService v1.9.0 schema](https://redfish.dmtf.org/schemas/v1/LogService.v1_9_0.json)
exposes a `DownloadRawLog` action whose response, `DownloadRawLogResponse`,
carries a required `DownloadURI` property naming the location to download the
raw log from. The log is not returned in the action response itself.

## Requirements

- The BMC must serve the console logs it retains in the console log directory in
  a single request, as the files it holds rather than as a line-per-entry
  collection.
- The caller must not have to know how many consoles exist, how many server
  instances serve them, or how those were configured.
- The files must be served as written, without reformatting or filtering, so
  that what the client receives can be compared against what is on the BMC and
  read with ordinary tools.
- The feature must not grow persistent storage on the BMC. BMC filesystems are
  small and shared with dumps and firmware images, and an archive duplicates
  data the BMC already holds.

## Proposed Design

[obmc-console](https://github.com/openbmc/obmc-console) gains a service that
collects the console log files into a compressed archive and returns it over
D-Bus. bmcweb advertises this as the Redfish `DownloadRawLog` action and serves
the content.

```mermaid
sequenceDiagram
    participant Client
    participant bmcweb
    participant Archive as archive service (new)
    participant Logs as /var/log/obmc-console

    Note over Archive: new service in obmc-console
    Note over bmcweb: existing, gains the DownloadRawLog action

    Client->>bmcweb: POST LogService.DownloadRawLog
    bmcweb-->>Client: DownloadURI
    Client->>bmcweb: GET DownloadURI
    bmcweb->>Archive: GetLog()
    Archive->>Logs: read the directory
    Logs-->>Archive: the files it holds
    Archive->>Archive: read the files, write tar.gz
    Archive-->>bmcweb: unixfd
    bmcweb-->>Client: archive content
```

### D-Bus interface

`xyz.openbmc_project.Console.LogArchive` is served on
`/xyz/openbmc_project/console` and provides one method, `GetLog`, which takes no
arguments and returns a `unixfd` for a `tar.gz`. There is one such archive for
the system and it holds every console log file found, so the method takes no
console argument and there is no case in which it has to choose between
consoles. It defines these errors:

- `xyz.openbmc_project.Console.LogArchive.Error.NoLogFilesFound` — no console
  log file is present. This is the expected result on a system whose consoles
  are configured without logging.
- `xyz.openbmc_project.Common.File.Error.Open` — a console log file cannot be
  opened, or the archive itself cannot be created. A file rotated away between
  enumeration and open falls here.
- `xyz.openbmc_project.Common.File.Error.Read` — a log file was opened but
  cannot be read.
- `xyz.openbmc_project.Common.File.Error.Write` — the archive cannot be written,
  the expected cause being no space on the filesystem holding it.

No new interface is added to the console objects themselves, and the console
servers are unchanged.

### Collecting the files

The archive service collects everything in `/var/log/obmc-console`. It applies
no pattern to the names and makes no assumption about how many files a console
keeps, so the per-console files, the timestamped copies and the rotated copy
obmc-console holds beside each are all collected by virtue of being there. A
console's log file is in the archive because of where it is, not because of what
it is called.

Each file is stored under its own name, which is unique because the files share
a directory. A reader gets the files back exactly as the BMC holds them, under
the names the BMC holds them by.

`GetLog` is served by a process of its own rather than added to a console
server, because a console server knows only the consoles it was configured with
and a system may run several of them. The archive covers the system, so it is
not any one server's to answer for.

### Scope of the collection

The archive holds what is in that directory. A machine that keeps its console
log files elsewhere is not covered, and the archive it receives is empty rather
than wrong — `NoLogFilesFound` is returned and nothing is silently substituted.
Such a machine is brought in by pointing its `logfile` and `logfile-timestamped`
keys into the directory, which is a change to that machine's configuration and
not to this design.

Every machine in the tree needs that change, since the files are flat in
`/var/log` today. The directory is worth the move: it is what makes the archive
definable without name rules, and a name rule is a convention obmc-console does
not enforce, so a machine that departed from it would lose its logs from the
archive with nothing to show that anything was missed. A directory cannot fail
that way — a file is either in it or it is not. obmc-console's default should
move into the directory with them, so that a console configured with no
`logfile` at all is still collected.

This is a deliberate trade. Reporting each console's log files on its own D-Bus
object would cover every machine whatever it configured, at the cost of a new
interface on every console and a change to every console server. A directory
needs neither.

### Archive lifetime

The archive is transient. It exists only for the download that asked for it: the
BMC retains no archive between requests, an archive that is never downloaded is
never built, and a download that fails or is abandoned leaves nothing behind.
This is what keeps the feature from growing BMC storage; how it is upheld is
left to the implementation.

`GetLog` is called when the client fetches the download URI, not when the action
is invoked, so nothing is held between the two requests. The archive therefore
reflects the logs at the time of download rather than at the time the action was
invoked, which is sufficient here because the console log files are append only.

### Redfish

bmcweb advertises `#LogService.DownloadRawLog` on the `HostLogger` log service
only when the `xyz.openbmc_project.Console.LogArchive` interface is present. The
action returns a `DownloadURI`, as the schema requires, and bmcweb serves the
archive at that location from the descriptor returned by `GetLog`.

## Alternatives Considered

- Publishing each console's log files as a property on that console's own D-Bus
  object, and collecting the archive from what the consoles report. This covers
  a machine whatever it configures, because the server that resolved the path is
  the one reporting it, and it attributes each file to a console. Not chosen
  because it adds an interface to phosphor-dbus-interfaces and a publisher to
  every console server to reach files that are, in practice, in one place
  already.
- Reusing `xyz.openbmc_project.Common.FilePath` for that purpose, which already
  describes the relationship between an object and a file. It carries a single
  `Path`, and a console can retain both a `logfile` and a `logfile-timestamped`,
  with a rotated copy of each, so one of the two would go uncollected.
- An archive per console, served from each console's own object. The caller
  would then have to enumerate the consoles and make one request per console,
  and would have to reassemble the result, which is the cost this design sets
  out to remove.
- Having the archive service read the console configuration and derive the file
  set from it. This was an earlier form of this design. Rejected because there
  is no single configuration to read: each server instance is started with its
  own `--config`, so the set of configuration files is only discoverable by
  inspecting service units, and a configuration that exists does not mean a
  server is running with it.
- Having bmcweb build the archive itself, so that no new D-Bus interface would
  be needed. Not chosen because it puts collection and compression of an
  unbounded amount of data in the web server.
- Following the dump pattern, where `xyz.openbmc_project.Dump.Entry` provides
  `GetFileHandle` and bmcweb serves the content from an attachment URI on a
  persistent entry resource. This would work — the entry can be created on
  demand. It is not chosen because a dump entry is meant to persist: a dump is
  created once, then listed, downloaded again and deleted later. A console log
  archive is built for one download and discarded, so an entry would be created
  and deleted within that download, every time, for no benefit.

## Impacts

- The BMC collects and compresses the console logs when an archive is requested.
  The cost is proportional to the retained log volume and is incurred only on
  request.
- The archive service reads the log files. It does not write to them, hold them
  open beyond the read, or coordinate with the console servers, so consoles stay
  usable while an archive is built and obmc-console's own logging and rotation
  are unaffected. A rotation during the read can drop a rotated copy from the
  archive; the live file is still collected.
- Nothing other than bmcweb consumes `xyz.openbmc_project.Console.LogArchive`,
  so the service failing, stopping or restarting is contained to this action.
  bmcweb then stops advertising `DownloadRawLog`, and the rest of the
  `HostLogger` log service is unaffected because the entry collection is read
  from the same files without going through this service. A restart during a
  download fails that transfer and the client retries, and because the archive
  is transient nothing accumulates.
- The archive describes the console log files present when the request is
  served. A console whose server has never run has written no file and so
  contributes nothing.

### Organizational

The following repositories are involved in this feature:

- [obmc-console](https://github.com/openbmc/obmc-console) gains the archive
  service, and its default log file moves into the directory.
- [phosphor-dbus-interfaces](https://github.com/openbmc/phosphor-dbus-interfaces)
  gains the `xyz.openbmc_project.Console.LogArchive` interface.
- [bmcweb](https://github.com/openbmc/bmcweb) gains the `DownloadRawLog` action
  on the `HostLogger` log service.

## Testing

### Unit Test

- Collection with the directory absent, empty, holding one file, and holding
  per-console files with their timestamped copies and rotated copies beside
  them.
- Archive generation with no console log files present, with one, and with
  several.
- The errors: nothing to collect, a file that cannot be opened or read, and no
  space to write the archive.

### Integration Test

- `GET` the `HostLogger` log service and confirm the action is advertised only
  when the archive service is running.
- `POST` the action, follow the `DownloadURI`, and confirm the archive expands
  to the console log files on the system.
