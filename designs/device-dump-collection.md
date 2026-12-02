# Device Dump Collection

Author: JY Voon <jvoon@nvidia.com>

Other contributors: None

Created: December 2, 2026

## Problem Description

Every dump produced outside the BMC needs type-specific code in
phosphor-debug-collector, and collector services learn about a request only by
watching for new dump entries. Nothing decides which service owns a device, so
two services can collect for the same request. Redfish clients cannot discover
which devices can be dumped or request a dump of one of them.

Goals:

- phosphor-debug-collector manages requests and entries only.
- A service adds dump support for a device by implementing one D-Bus interface.
- Every dumpable device has its own `CreateDump` object in
  phosphor-debug-collector, owned by exactly one collector.
- Redfish clients list dumpable devices and request a dump of one of them.

## Background and References

- [Dump Manager design](dump-manager.md): the `Dump.Create` and `Dump.Entry`
  interfaces implemented by
  [phosphor-debug-collector](https://github.com/openbmc/phosphor-debug-collector).
- Redfish DSP0268: `LogService.CollectDiagnosticData` accepts
  `DiagnosticDataType` `Device` with a `TargetDevice` link (LogService v1_8_0).
  `LogEntry` reports the device in `Links/OriginOfCondition`. `ActionInfo` lists
  allowed parameter values.
- A D-Bus method can return a Unix file descriptor, letting the service stream
  data after the call returns.

## Requirements

- phosphor-debug-collector owns the entry lifecycle: ID, storage, completion,
  offload, delete, and restore after restart.
- Exactly one collector is invoked per request.
- A collection can take minutes and span a host reboot.
- A failed or hung collection leaves the entry `Failed`.
- Redfish payloads contain no D-Bus object paths.
- `CreateDump` on the existing `/xyz/openbmc_project/dump/<type>` objects is
  unchanged.
- The feature is a phosphor-debug-collector meson option.

## Proposed Design

```text
 Redfish client
      |
      v
 +---------+  CreateDump on       +-----------------------------------+
 | bmcweb  |  dump/<type>/<id>    | phosphor-debug-collector          |
 |         | -------------------> |  /xyz/openbmc_project/dump/<type> |
 +---------+                      |   +- <id>  Dump.Create  (device)  |
                                  |   +- entry/<n>          (entries) |
                                  +-----------------------------------+
                                     ^ discover          | Collect(Id, P)
                                     | (object mapper)   | -> unixfd
                                     |                   v
                            +---------------------------------------+
                            | Collector object                      |
                            | xyz.openbmc_project.Dump.Collector    |
                            | dump_target -> inventory item         |
                            +---------------------------------------+
                              | collector service: pldmd,
                              | nvidia-gpu, openpower-debug-collector
                              v
                            device (host firmware, GPU, NIC, CPU)
```

### Collector interface

Collector services implement `xyz.openbmc_project.Dump.Collector` on one object
per device they can dump:

- `Collect(Id, Parameters) -> Fd`: returns at once with a descriptor. The
  collector writes the dump into it in the background and closes it.
- `CollectionFinished(Id, Status)` signal: `Completed` or `Failed`, emitted
  after the descriptor is closed.
- `Timeout` property: maximum collection time in seconds.
- `dump_target` / `dump_collector` association to the device's inventory object.

A collection that spans a host reboot keeps the descriptor open until the data
is available.

### Device dump objects

phosphor-debug-collector finds collector objects through the object mapper and
creates `/xyz/openbmc_project/dump/system/<id>` for each device, where `<id>` is
the last element of the inventory path. The object implements `Dump.Create` and
a `target` / `dump_device` association to the inventory object.

The object exists only while exactly one collector claims the device. If a
second collector claims it, the object is removed and both owners are logged.

### Request handling

When `CreateDump` is called on a device dump object, phosphor-debug-collector:

1. Rejects the request with `Unavailable` if the device is already being dumped.
2. Creates `/xyz/openbmc_project/dump/system/entry/<n>` as `InProgress`,
   associated with the inventory object.
3. Calls `Collect` and reads the descriptor into the entry's file.
4. Marks the entry `Completed` on end-of-file plus `CollectionFinished`
   `Completed`. Otherwise, on a `Failed` signal, an error, or timeout, it marks
   the entry `Failed` and removes the file.

Entries still `InProgress` at startup are marked `Failed`.

### bmcweb

- `CollectDiagnosticDataActionInfo` lists the Redfish URIs of all device dump
  objects as `TargetDevice` values, found through their `target` association.
- `CollectDiagnosticData` with `Device` and `TargetDevice` maps the URI to the
  device dump object, calls `CreateDump` there, and returns a Task.
- The `LogEntry` sets `Links/OriginOfCondition` to the device.

### End-to-end flow

```text
 Client           bmcweb            debug-collector       collector
   |                 |                     |                   |
   |                 |                     |<- discover -------| 0
   |                 |                     |   create          |
   |                 |                     |   dump/system/<id>|
 1 |-- GET --------->|                     |                   |
   |   ActionInfo    |-- list <id> ------->|                   |
   |<-- device URIs -|                     |                   |
 2 |-- POST -------->|                     |                   |
   |   Device + URI  |-- CreateDump ------>|                   |
   |                 |   on <id>           | 3 entry/<n>       |
   |<-- Task --------|<--------------------|   InProgress      |
   |                 |                     |-- Collect ------->| 4
   |                 |                     |<-- fd ------------|
   |                 |                     |<== dump data =====| 5 from device
   |                 |                     |<-- Finished ------|
   |                 |                     | 6 Completed       |
 7 |-- GET --------->|-- GetFileHandle --->|                   |
   |   attachment    |                     |                   |
   |<== dump file ===|                     |                   |
```

## Alternatives Considered

- **Collectors react to new entries.** Any number of services could collect for
  the same entry, and phosphor-debug-collector could not time out a collection
  that never finishes.
- **Device passed as a `CreateDump` parameter.** Devices would not appear in the
  dump manager's tree, and a device claimed by two collectors would only be
  found when a client asks for a dump.
- **`Collect` blocks until done.** D-Bus calls time out after about 25 seconds,
  which is shorter than many dumps.
- **phosphor-debug-collector reads transport file objects directly.** Every
  transport would need new code in phosphor-debug-collector.
- **OEM Redfish resource listing devices.** `ActionInfo` already does this in
  the standard schema.

## Impacts

- API: new `Dump.Collector` interface and associations in
  phosphor-dbus-interfaces. Redfish uses only standard schema.
- Security: `CreateDump` parameters can contain passwords, which collectors must
  not log. Collectors should accept `Collect` only from the dump manager.
- Upgradability: existing dump types keep working until their collector adopts
  the interface.

### Organizational

- Does this proposal require a new repository? No.
- Repositories to modify: phosphor-dbus-interfaces, phosphor-debug-collector,
  bmcweb, and collector services as they adopt the interface (pldm,
  dbus-sensors, openpower-debug-collector).

## Testing

- phosphor-debug-collector unit tests with a mock collector: success, failure,
  timeout, collector added and removed, two collectors for one device, busy
  device, and restart during collection.
- bmcweb unit tests for the URI mapping and `ActionInfo`.
- On hardware: request a device dump through Redfish, download it, and run the
  Redfish Service Validator.
