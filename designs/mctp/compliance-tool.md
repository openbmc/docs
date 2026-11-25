# MCTP Stack Compliance Tool for OpenBMC

Author: Rajeswari Ravichandran

Other contributors: Javaneh, Mahendra

Created: August 31, 2026

## Problem Description

As OpenBMC adoption grows across vendors, ensuring that the MCTP
endpoints connected to a BMC (such as GPUs, NICs, and storage
controllers) conform to DMTF specifications becomes increasingly
important. This proposal introduces [`mctp-stack-compliance-tool`][5], 
a standalone, open-source compliance testing tool that runs on the BMC
and, acting as the MCTP requester, validates the MCTP
([DSP0236][1]), PLDM ([DSP0240][2]), and SPDM ([DSP0274][3])
responses of those connected
endpoints -- both mandatory and optional commands -- against the
published DMTF standards at the byte level. "MCTP stack" refers to
MCTP together with the PLDM and SPDM protocols carried over it. The
tool exercises endpoints with spec-derived test vectors and produces
structured pass/fail verdicts tied to spec section citations, giving
developers and CI systems a reliable, automated way to verify
protocol conformance.

An implementation is available for review and provides positive,
negative, truncated, and idempotency test variants across the
supported protocol command catalog.

## Scope

**In scope**

- MCTP Control (DSP0236), PLDM Type 0 (Base) and Type 2 (Platform
  Monitoring) (DSP0240), and SPDM (DSP0274) compliance testing.
- Live testing of BMC-connected endpoints and offline pcap analysis.
- CLI interface, with HTML, CSV, and log output.

**Out of scope**

- PLDM Types 1 and 3-6 (BIOS, FRU, firmware update, Redfish).
- SPDM session-based operations.
- Testing the kernel's MCTP support, and packet-level MCTP behavior
  such as sequence-number handling, SOM/EOM flags, and fragmentation
  and reassembly edge cases (see Definitions). These would require
  raw packet injection below AF_MCTP and could be a future extension.
- Protocol emulation or endpoint implementation.
- GUI interface.

## Background and References

The DMTF (Distributed Management Task Force) publishes a family of
management protocols used by BMCs to communicate with platform
devices such as GPUs, NICs, and storage controllers:

- **MCTP** (Management Component Transport Protocol,
  [DSP0236 v1.3.3][1]): Transport layer for BMC-to-device
  communication with endpoint addressing, routing, and message
  fragmentation. Each device gets an Endpoint ID (EID, range 1-254).
  MCTP delivers messages regardless of the physical wire (I2C, PCIe,
  USB, etc.).

- **PLDM** (Platform Level Data Model, [DSP0240 v1.2.0][2]):
  Higher-level request-response protocol riding on MCTP for platform
  monitoring, firmware update, and device discovery.

- **SPDM** (Security Protocol and Data Model, [DSP0274 v1.4.0][3]):
  Cryptographic device authentication and attestation over MCTP. The
  tool supports SPDM versions 1.0.x through 1.4.x, using the latest
  available revision for each supported version.

The tool uses the Linux AF_MCTP socket interface, which
enables userspace applications to send and receive MCTP messages
directly. The tool has been tested on Linux kernel 6.18:

```text
  User program (this tool)
       |
       | AF_MCTP socket (sendto / recvfrom)
       v
  Linux Kernel MCTP subsystem
       |
       | fragmentation, routing, tag management
       v
  Physical bus driver (I2C, PCIe, etc.)
       |
       v
  Hardware device (GPU, NIC, storage controller, ...)
```

OpenBMC already hosts MCTP infrastructure (`mctpd`,
`dbus-sensors`) and PLDM/SPDM daemons, but none of these provide
compliance validation.

Existing approaches include manual scripts, proprietary
vendor-specific test harnesses, and protocol emulators such as
[spdm-emu][4]. The proposed tool complements these approaches by
providing automated, byte-level conformance validation with DMTF
section citations across MCTP, PLDM, and SPDM. Its use of AF_MCTP
allows the same validation workflow to be used with the OpenBMC
ecosystem and supported endpoint bindings.

### Users

The primary users are:

1. **BMC platform developers** validating that the MCTP endpoints
   connected to their BMC conform to DMTF specifications before
   shipping.

2. **OpenBMC CI systems** running automated compliance checks as part
   of integration testing to catch protocol regressions.

3. **Device vendors** verifying that their PCIe/USB/I2C devices
   respond correctly to MCTP control, PLDM, and SPDM commands from
   the BMC.

### Definitions

- **AF_MCTP**: The Linux socket address family for MCTP. The kernel
  handles fragmentation, routing, and tag management for messages
  sent and received on these sockets.

- **BMC**: Baseboard Management Controller, the embedded controller
  that runs OpenBMC.

- **Binding**: The physical medium and associated MCTP transport
  binding that carries MCTP packets to an endpoint, such as
  I2C/SMBus, or USB. Some commands apply only to specific
  bindings.

- **BTU**: Baseline transmission unit, the minimum MCTP packet
  payload size that every endpoint must support (64 bytes).

- **CI**: Continuous integration.

- **EID**: Endpoint ID, the numeric address of an MCTP endpoint.

- **Endpoint under test (target device)**: An MCTP endpoint connected
  to the BMC, such as a GPU, NIC, or storage controller, to which the
  tool sends requests and whose responses it validates. The BMC's own
  MCTP endpoint is not a target.

- **MCTP stack**: MCTP together with the PLDM and SPDM protocols
  carried over it.

- **NETLINK_ROUTE**: The Linux kernel netlink interface that the tool
  queries to discover MCTP interfaces, routes, neighbors, and network
  IDs.

- **Packet sequence number**: The 2-bit counter in the MCTP packet
  header that orders the packets of a multi-packet message.

- **Pcap**: A packet-capture file format (for example, produced by
  `tcpdump`) that the tool analyzes offline in pcap mode.

- **PCIe VDM**: PCIe Vendor Defined Messaging, an MCTP binding over
  PCIe.

- **PDR**: Platform Descriptor Record, a PLDM record that describes
  an entity, sensor, or effecter exposed by a device.

- **Requester**: The party that sends a request message and waits for
  the response. The tool is the requester and the endpoint under test
  is the responder.

- **SOM/EOM**: The start-of-message and end-of-message flags in the
  MCTP packet header that mark the first and last packets of a
  multi-packet message.

- **TID**: PLDM Terminus ID, which identifies a PLDM terminus.

- **VCA**: The SPDM Version, Capabilities, and Algorithms handshake
  that must complete before most other SPDM commands can be issued.

[1]: https://www.dmtf.org/sites/default/files/standards/documents/DSP0236_1.3.3.pdf
[2]: https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.0.pdf
[3]: https://www.dmtf.org/sites/default/files/standards/documents/DSP0274_1.4.0.pdf
[4]: https://github.com/DMTF/spdm-emu
[5]: https://github.com/ocp-hm-openbmc-opf-ami/mctp-stack-compliance-tool

## Requirements

### Functional Requirements

- Test MCTP Control Protocol commands defined in DSP0236 sections
  12.3 through 12.23, plus a composite discovery workflow.

- Test PLDM Base commands defined in DSP0240 sections 8.1 through
  8.4 (5 commands plus a multi-step discovery workflow), and the
  implemented PLDM Type 2 Platform Monitoring command catalog.

- Test SPDM commands defined in DSP0274 sections 10.2 through 10.10
  (7 commands with VCA state machine management), supporting SPDM
  versions 1.0.x through 1.4.x, where x is the latest available
  revision of the selected version.

- Support both **live mode** (AF_MCTP kernel sockets, sending requests
  to endpoints on the BMC) and **pcap mode** (offline analysis of
  captured MCTP traffic).

- Produce HTML, CSV, and log output with per-endpoint, per-command
  results, including byte-level annotations and spec section
  citations.

- Support binding-aware test filtering (e.g., discovery commands
  only applicable to PCIe VDM endpoints per DSP0236 section
  12.14-12.16).

### Non-Functional Requirements

- Must not depend on vendor-specific MCTP daemons for core
  operation. Endpoints are addressed by EID using the kernel route
  and neighbour tables, or directly by interface index and physical
  address (extended addressing).

- Must use AF_MCTP sockets as the primary live transport. The tool
  has been tested on Linux kernel 6.18. The kernel's MCTP support is
  assumed to work and is not itself under test.

- Must be extensible to add new protocol commands and test variants
  without modifying core framework code.

### Configuration

The tool is configured via CLI arguments or a JSON configuration
file. Users specify the protocol, target EIDs, commands, and test
IDs. This falls into the "system-specific" option class -- each
deployment selects which endpoints and tests to run based on their
platform topology.

## Proposed Design

The tool uses a layered architecture with five major
subsystems. Each layer has a single responsibility:

```text
+-----------------------------------------------------------+
|  1. CLI Interface                                         |
|     Parses arguments and configuration and dispatches     |
|     test runs.                                            |
+-----------------------------------------------------------+
|  2. Test Runner                                           |
|     Selects tests and endpoints, runs them in live or     |
|     pcap mode, collects results, and generates reports.   |
+-----------------------------------------------------------+
|  3. Protocol Validators                                   |
|     Per-command tests that build requests and validate    |
|     responses byte by byte.                               |
|  +--------------+ +--------------+ +--------------+       |
|  | MCTP Control | |     SPDM     | |     PLDM     |       |
|  +--------------+ +--------------+ +--------------+       |
+-----------------------------------------------------------+
|  4. Live Transport                                        |
|     Sends and receives MCTP messages over AF_MCTP         |
|     sockets.                                              |
+-----------------------------------------------------------+
|  5. Input and Output Support                              |
|  +----------------+ +----------------+ +---------------+  |
|  | Kernel topology| | Pcap parsing   | | HTML, CSV,    |  |
|  | query          | | and reassembly | | and log output|  |
|  +----------------+ +----------------+ +---------------+  |
+-----------------------------------------------------------+
```

### Target Devices and Host Platform

The tool runs on the BMC and always acts as the requester: it sends
MCTP requests from the BMC to a target EID and validates the
responses.

**Target devices**: Endpoints under test that are reachable through
the BMC's kernel MCTP network, over any binding the kernel supports.
This includes MCTP bridges, whose control-protocol responses (for
example, routing table queries) are tested like those of any other
endpoint, and endpoints behind a bridge that are addressed explicitly
by EID. The tool tests the responses of endpoints; it does not
validate the forwarding of packets through a bridge.

**Host platform**: An OpenBMC BMC running a Linux kernel with
AF_MCTP support (tested on kernel 6.18), with an MCTP interface
and route configured to each target EID. Testing from the BMC
exercises the same BMC-to-device communication path used in
deployment. The tool does not depend on `mctpd` or other
vendor-specific services; it needs only a working kernel MCTP route
to each target EID. The tool does not assign EIDs or configure
routes. Target EIDs are specified explicitly or discovered from the
kernel neighbour table, and must be assigned beforehand by other
means (for example, `mctpd` or manual configuration). Commands such
as Set Endpoint ID and Allocate Endpoint IDs are sent only as
explicitly selected test cases.

Pcap mode performs offline analysis of traffic captured on the BMC
and does not send any MCTP traffic.

### Live and Offline Operation

The tool supports both live (online) and offline operation, and the
same protocol validators are used in both:

- **Live mode**: Sends MCTP requests to endpoints and receives their
  responses using AF_MCTP sockets. The kernel handles fragmentation,
  reassembly, and routing, so the tool operates on whole MCTP
  messages.
- **Offline mode**: Analyzes MCTP traffic that was previously
  captured to a pcap file (for example, with `tcpdump`), which allows
  regression testing without hardware.

### External Interfaces

- **Command line and configuration**: The command-line interface
  provides `list`, `test`, `capture`, and `raw` commands, and accepts
  command-line or JSON configuration. It returns process exit codes
  suitable for scripting and CI use.
- **Live endpoint access**: For live runs, the tool uses AF_MCTP
  sockets to communicate with endpoints and `NETLINK_ROUTE` queries
  to discover kernel-known topology, bindings, and network IDs.
- **Pcap input**: For offline runs, the tool accepts pcap capture
  files of MCTP traffic, for example captured on the BMC with
  `tcpdump`. This is the interface for analysis without live
  hardware, and the same validators are used as in live mode.
- **Reports**: The tool writes HTML reports, a CSV results file, and
  log output to the selected output directory.

The tool introduces no D-Bus interfaces and does not change existing
OpenBMC API contracts.

### State Management

The tool is an on-demand process and does not own persistent platform
state. Per-run state consists of selected endpoints, filters,
captured exchanges, and execution records. Protocol state lasts only
for the active run; for example, the tool completes SPDM VCA
negotiation before running commands that require it. Endpoint state
is changed only by explicitly selected test commands, such as address
or rate-limit operations.

### Test Catalog

Tests are organized per protocol command. Each command has a set of
test variants, such as positive, negative, truncated, and idempotency
cases. Each variant specifies the request to send, whether a valid
response is expected or the device should silently drop a malformed
request, and how the response is validated byte by byte against the
specification.

### Compliance Verdicts

Each test produces one of the following verdicts:

| Verdict       | Meaning                                        |
|---------------|------------------------------------------------|
| Pass          | Response is fully spec-compliant               |
| Fail          | Response violates the specification            |
| NotTested     | Test could not run (unreachable, skipped)      |
| NotApplicable | Test does not apply (e.g., wrong binding)      |

#### Handling of Optional and Conditional Commands

DSP0236, DSP0240, and DSP0274 each designate some commands, and some
features within otherwise-mandatory commands, as optional or
conditional on capabilities the endpoint advertises -- for example,
discovery commands that only apply to PCIe VDM bindings, or rate- and
interface-query commands a device is permitted to decline. The tool
treats "does not implement an optional command" as a distinct outcome
from "implements it incorrectly," so it does not report a Fail
against a compliant endpoint that has simply chosen not to implement
an optional feature.

The catalog encodes optionality per command using two mechanisms:

- **Binding-aware filtering**: commands that apply only to specific
  physical transports (e.g., Prepare-for-Endpoint-Discovery,
  Endpoint-Discovery -- PCIe VDM only) are marked NotApplicable when
  run against an endpoint on a binding that does not support them,
  and their malformed-request variants are skipped rather than
  executed.

- **Permissive completion-code handling**: for commands the spec
  allows an endpoint to reject or ignore (e.g., Query-Rate-Limit,
  Query-Supported-Interfaces), the valid-request test variant accepts
  either the fully spec-compliant response or the spec-defined "not
  supported" completion code (or, where the spec permits it, a silent
  drop) as a Pass. Any other response is a Fail.

Verdicts distinguish these cases explicitly in report output:
NotApplicable records that a test does not apply to the endpoint's
binding or configuration, and NotTested (with a ProtocolUnsupported
reason) records that the endpoint did not advertise the message type
or capability required to run the test at all. Both are reported
separately from Fail in the HTML, CSV, and log output so reviewers
can distinguish unimplemented optional behavior from spec violations.
The same verdict model and mechanisms apply uniformly across MCTP,
PLDM, and SPDM, since optionality handling is implemented in the
shared test-catalog and result types rather than per protocol.

### MCTP Control Protocol (DSP0236)

The initial catalog covers 18 MCTP Control commands from DSP0236
sections 12.3 through 12.23, plus a composite discovery workflow.
The workflow is a pseudo-command that coordinates multiple MCTP
Control exchanges; it is not counted as a separate DSP0236 command.
Each test validates the MCTP control header, completion code, and
command-specific response fields as applicable to the selected
command.

Commands 0x0B, 0x0C, and 0x0D are binding-aware: they apply only to
PCIe VDM endpoints. The tool detects each endpoint's physical
transport type and marks these tests NotApplicable on I2C/SMBus
endpoints.

### SPDM (DSP0274)

SPDM provides device authentication. Before most commands can be
issued, both sides must complete a VCA (Version-Capabilities-
Algorithms) handshake. The tool performs this sequence before
running tests that require negotiated protocol state.

The tool automatically performs the VCA handshake before running any
command that requires it. It negotiates and validates SPDM versions
1.0.x through 1.4.x, using the latest available revision for the
selected version. SPDM messages use MCTP message type 0x05.

The initial SPDM catalog covers version negotiation, capability and
algorithm negotiation, digest and certificate retrieval, challenge,
and measurement operations. It also validates the applicable DSP0274
response-time budgets.

### PLDM (DSP0240)

PLDM Type 0 (Base) provides the discovery layer. The catalog covers
the TID, version, type, and command discovery operations, including a
composite discovery workflow with cross-consistency checks.

The implementation also includes a PLDM Type 2 (Platform Monitoring)
catalog. It covers PDR repository queries, sensor and effecter reads
and updates, event receiver configuration, platform event messages,
and event-log operations. This coverage is complementary to Type 0
discovery and enables functional and regression testing of the wider
MCTP PLDM stack.

### MCTP Packet Reassembly

Multi-packet MCTP messages are reassembled per DSP0236 section
8.2.1. The reassembler tracks fragments by {srcEid, dstEid,
messageTag, tagOwner} and uses the 2-bit packet sequence counter to
order them. It is used only in pcap mode, where the tool sees raw
fragments from the capture file, and exists so that captured
messages can be fed to the same validators as live responses. It is
passive analysis of captured traffic: a fragment with an unexpected
sequence number causes the partial message to be discarded, and no
verdict is produced about the endpoint's reassembly behavior. In
live mode the kernel performs reassembly (see Live and Offline Operation).

### Report Generation

The tool generates self-contained HTML reports with overall,
per-endpoint, detailed response, and issue views. It also produces a
CSV result file for CI processing and log output for troubleshooting
and audit use. Reports identify each verdict and include applicable
specification references and response annotations.

## Alternatives Considered

### Extend existing OpenBMC daemons with test modes

Adding compliance test capabilities to `mctpd` or `pldmd` was
considered. This was rejected because it couples test logic with
production daemon code, increasing complexity and risk. Daemons have
different lifecycle requirements (always-on service vs. on-demand
tool). A standalone tool can also be run from development hosts, not
just BMCs.

### Shell-script-based testing

Using shell scripts with `mctp` CLI utilities was considered. This
was rejected because shell scripts cannot perform byte-level
response validation with spec section citations, produce no
structured reporting, are difficult to maintain for 30+ commands
with 10+ variants each, and cannot handle SPDM state machines or
MCTP packet reassembly.

### Use DMTF spdm-emu

The DMTF [spdm-emu][4] provides SPDM protocol emulation. It was
rejected because it focuses on emulation rather than compliance
validation (no pass/fail verdicts against spec requirements), covers
only SPDM (not MCTP Control or PLDM), and does not integrate with
the OpenBMC AF_MCTP transport.

### Vendor-specific test harnesses

Several vendors maintain internal MCTP/PLDM test tools. These were
rejected because they are not publicly available, often depend on
vendor-specific transport layers, and no single tool covers MCTP +
PLDM + SPDM comprehensively.

## Impacts

### API Impact

None. The tool is a standalone binary that uses existing
kernel AF_MCTP sockets. It does not expose D-Bus interfaces or
modify any existing OpenBMC APIs.

### Security Impact

Minimal. The tool sends protocol-compliant (and intentionally
malformed) requests to MCTP endpoints for testing purposes. It
should only be used in development and test environments. The tool
does not store credentials or sensitive data.

### Documentation Impact

A README documenting build instructions, usage examples, and
supported test coverage will be provided in the repository.

### Performance Impact

None. The tool runs on-demand and does not affect BMC runtime
performance.

### Developer Impact

None. The tool is a standalone test utility that is used selectively
when validating MCTP endpoints. It does not change any existing
OpenBMC component, interface, or build, so developers do not need to
account for it when working on other parts of OpenBMC or when
considering production use cases.

### Upgradability Impact

None. The tool is built with meson into a single `compliance-tool`
executable. For OpenBMC, it is packaged by an optional Yocto recipe
and included in development or test images as required. It installs
no systemd services, D-Bus interfaces, or configuration files, has no
persistent state, and is run on demand from the BMC shell. Upgrading
the tool means replacing the binary.

### Organizational

- Does this proposal require a new repository? **Yes**

- Who will be the initial maintainer(s) of this repository?
  - Nagavarapu Sai Pavan (Active Contributor)
  - Aravinth S (Active Contributor)
  - Rajeswari Ravichandran (New Contributor)
  - Balamurugank (New Contributor)
  - Mahendra Kumar Kodidala (New Contributor)
  - Javaneh Taghipour (New Contributor)

- Which repositories are expected to be modified to execute this
  design?
  - New repository: `openbmc/mctp-stack-compliance-tool` (the tool itself)
  - `openbmc/openbmc` (meta-layer recipe for Yocto integration,
    optional)

## Testing

The tool is validated at two levels: component-level unit testing and
end-to-end functional testing.

### Unit Testing

Component-level logic that does not require live hardware or a real
endpoint -- response validators, the pcap parser, MCTP packet
reassembly, and the JSON config parser -- is covered by unit tests
written with the GoogleTest (gtest/gmock) framework. Test binaries
are registered as Meson `test()` targets alongside the existing
`meson.build`, so the suite runs with the standard `meson test`
invocation and integrates with any CI system that already drives
Meson-based projects, without requiring a separate test runner or
hardware access. GoogleTest is the test framework; Meson is the build
system and test-execution mechanism that discovers and runs it. Unit
tests exercise each validator against canned request/response byte
sequences (valid, malformed, and truncated) so that regressions in
byte-level checks are caught without a live endpoint.

This unit-test suite is scoped as near-term follow-up work to this
design; it is not yet implemented in the snapshot under review, so
upstream reviewers can evaluate the architecture and test-catalog
design before the full GoogleTest suite lands.

### Functional Testing

Initial validation is performed through functional testing against
available MCTP endpoints. The live path verifies request transmission,
response validation, endpoint selection, and generated compliance
results end-to-end over AF_MCTP. The offline path replays captured
MCTP traffic (`.pcap`) through the same protocol validators used in
live mode, exercising packet parsing and reassembly without requiring
hardware.

OpenBMC CI integration is not addressed in this section; see the CI
and reporting requirements under separate review.
