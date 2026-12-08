# NVIDIA CPU Inventory Support in dbus-sensors

Author: JY Voon <jvoon@nvidia.com>

Other contributors: None

Created: December 8, 2026

## Problem Description

Nvidia CPU reports SOCAMM inventory to the BMC as a JSON document carried in an
OEM PLDM platform event. Propose a new daemon to decode and publish the SOCAMM
data received by pldmd. `pldmd` receives the event but does not parse its
payload, so the inventory never reaches D-Bus and the corresponding Redfish
resources are empty.

A daemon is needed to parse the JSON document received from `pldmd` and publish
the decoded SOCAMM inventory on the standard D-Bus inventory interfaces that
`bmcweb` already serves.

## Background and References

- DMTF DSP0248, _PLDM for Platform Monitoring and Control Specification_
- DMTF DSP0236, _MCTP Base Specification_
- DMTF DSP2046, _Redfish Resource and Schema Guide_, for the `Processor`,
  `Memory`, `PCIeSlots` and `TrustedComponent` resources
- OpenBMC `phosphor-dbus-interfaces` and `docs/architecture/optionality.md`

## Requirements

The users of this solution are Redfish clients reading the `Processor`,
`Memory`, `PCIeSlots` and `TrustedComponent` resources, which `bmcweb` serves
from D-Bus inventory objects.

- Inventory reaches the BMC without depending on host firmware.
- The BMC fetches inventory from each SatMC by polling.
- Processor, memory, PCIe slot and TPM attributes are published on standard
  D-Bus inventory interfaces, so that `bmcweb` needs no change to serve them.
- A system carries one or more processor modules. Every module present is
  represented, and objects belonging to different modules never collide.

## Proposed Design

`pldm` gains an OEM handler for a vendor platform event that carries a whole
module's inventory as a JSON document. `pldmd` passes each reassembled document
to a new daemon, `nvidia-cpu`, by calling an `Import` method on it. `nvidia-cpu`
validates the document and publishes it as standard D-Bus inventory objects,
which `bmcweb` reads through the paths it already uses.

The work is split across two processes so that `pldmd` stays a transport for the
payload and never parses it, and so that the vendor-specific object model, its
JSON schema and the lifetime of the objects live in one service.

### Architecture

```text
  Redfish client      BMC                   Processor module
  --------------      ---                   ----------------

  +--------+     +-------------+
  | client |---->|   bmcweb    |
  +--------+     +------+------+
                        |
                        | reads inventory objects
                        v
               +------------------+
               |    nvidia-cpu    |
               | decode + publish |
               +--------+---------+
                        ^
                        | Import(tid, json)
                        |
               +--------+---------+  PollForPlatformEventMessage
               |      pldmd       | ----------------------------+
               |                  | <---------------------------+
               +------------------+    OEM event 0xFC (parts)   |
                                                                |
                                                  +-------------+--------+
                                                  |        SatMC         |
                                                  |   (one per module)   |
                                                  +----------------------+
```

1. SatMC collects the module's inventory and queues it as an OEM PLDM platform
   event.
2. `pldmd` polls SatMC for queued events with `PollForPlatformEventMessage` and
   reassembles the inventory document.
3. `pldmd` passes the document to `nvidia-cpu` through `Import`.
4. `nvidia-cpu` validates the document and publishes the D-Bus inventory
   objects.
5. `bmcweb` serves Redfish from those objects.

### How pldmd obtains the inventory information

#### Polling

`pldmd` configures each SatMC as an event source with `SetEventReceiver` and
retrieves its events with `PollForPlatformEventMessage`, as defined in DSP0248
clause 16.7. The poll runs as part of the existing per-terminus polling cycle in
`pldmd`, so no new timer or polling loop is introduced.

Event data larger than the terminus event buffer is transferred in parts. The
BMC walks the transfer flags from `GetFirstPart` through `GetNextPart` until the
terminus reports `End`, accumulating each chunk and checking the CRC32 of the
reassembled data, then acknowledges the event with `AcknowledgementOnly`.

#### Event class

Inventory is carried in a PLDM OEM platform event, event class `0xFC`. DSP0248
clause 16, Table 11, reserves event classes `F0h`–`FEh` for `oemEvent`, so no
standard event class semantics are implied. The handler lives under
`pldm/oem/nvidia` and is registered only when the OEM option is enabled.

#### Event data layout

The event data begins with a four-byte header followed by the payload:

| Field         | Width   | Value                                        |
| ------------- | ------- | -------------------------------------------- |
| `fmtVer`      | 1 byte  | `0x01`                                       |
| `fmtTyp`      | 1 byte  | `0x00` = full payload; other values reserved |
| `payloadSize` | 2 bytes | little endian, size of `payload`             |
| `payload`     | n bytes | UTF-8 JSON text                              |

`payloadSize` is 16 bits, so a single event carries at most 65535 bytes of JSON.
One event describes one processor module.

### How pldmd passes the inventory information to nvidia-cpu

`nvidia-cpu` owns a bus name and exposes a single method:

|           |                                               |
| --------- | --------------------------------------------- |
| Service   | `xyz.openbmc_project.NvidiaCpu`               |
| Object    | `/xyz/openbmc_project/nvidia_cpu`             |
| Interface | `xyz.openbmc_project.Inventory.Import`        |
| Method    | `Import(byte terminusId, string jsonPayload)` |

`pldmd` validates the four-byte header, checks that the buffer is at least
`4 + payloadSize` bytes, strips the header and passes the JSON text verbatim as
`jsonPayload`, with the TID of the terminus that sent the event. `pldmd` does
not parse the JSON. The whole document is passed in one call; the payload is
bounded at 65535 bytes by the event header, well inside the D-Bus message size
limit.

A caller of `Import` receives a D-Bus error if the document is rejected, so
`pldmd` can log it.

### D-Bus object model

`nvidia-cpu` publishes one object per inventory item, under
`/xyz/openbmc_project/inventory/system/`. Every object name is scoped by its
processor module. `<m>` is the document's `ProcessorModuleIndex`; `<k>` is the
item's index within that module.

| Item      | Object                                              | Interfaces                                                                 |
| --------- | --------------------------------------------------- | -------------------------------------------------------------------------- |
| Processor | `.../processors/ProcessorModule_<m>_CPU_<k>`        | `Item.Cpu`, `Decorator.Asset`, `Decorator.Revision`                        |
| Memory    | `.../dimm/ProcessorModule_<m>_Memory_<k>`           | `Item.Dimm`, `Decorator.Asset`                                             |
| PCIe slot | `.../pcieslot/ProcessorModule_<m>_Slot_<k>`         | `Item.PCIeSlot`, `Connector.Port`, `Decorator.LocationCode`                |
| TPM       | `.../trusted_component/ProcessorModule_<m>_TPM_<k>` | `Item.Tpm`, `Item.TrustedComponent`, `Decorator.Asset`, `Software.Version` |

Payload fields carry the same names as the interface properties they populate,
so the mapping is field-for-field. A `PortProtocol` value outside the
enumeration is published as `Unknown`.

### Interface additions required

New interface:

- `xyz.openbmc_project.Inventory.Import`, implemented by `nvidia-cpu`.

Additions to existing interfaces:

- `Inventory.Item.Dimm`: add `SOCAMM` to the `FormFactor` enumeration.
- `Inventory.Connector.Port`: add `MaxWidth`, the maximum number of lanes the
  port supports, and add `CXL` to the `PortProtocol` enumeration.
- `Inventory.Decorator.Revision`: add a property for the processor's `Version`
  payload field, distinct from the existing `Version`.
- `Inventory.Item.Tpm`: add `MajorSpecVersion`, the TPM specification major
  version.

Each addition is backward compatible and can be proposed on its own.

## Alternatives Considered

**Publish directly from the `pldmd` OEM event handler, with no new daemon.**
This removes a process and a D-Bus hop. It puts a JSON schema dependency and an
inventory object model inside `pldmd`, and `pldmd` would have to own the
published objects across module power transitions, which is unrelated to its
role as a PLDM requester. A separate daemon confines the vendor-specific payload
format to one process, and lets that process be restarted and its schema updated
without disturbing PLDM messaging.

**Hand the document over through `Decorator.VendorInformation` properties.**
`pldmd` would host one carrier object per module, with a routing key in
`CustomField1` and the JSON payload in `CustomField2`, and `nvidia-cpu` would
watch those objects. This needs no new interface. A property write has no return
value, so a rejected document is visible only in the `nvidia-cpu` log; `pldmd`
would keep up to 65535 bytes per module on D-Bus, readable by any client; and
the routing-key convention overloads a generic interface.

**Extend `phosphor-smbios-mdr`.** It already publishes CPU and DIMM inventory on
the target interfaces. Its input is an SMBIOS table produced by host firmware,
while this payload is a JSON document produced by SatMC without host
involvement, and the module-scoped object naming has no counterpart there.

**Describe the inventory with standard PLDM PDRs.** SatMC would expose each item
as an entity in a PDR entity association tree, and the `host-bmc` path in `pldm`
would build inventory from it. PDRs carry entity type and containment, but not
the attribute set required here, such as memory form factor, PCIe lane width and
TPM specification version, so a vendor payload would still be needed.

**Cache the last document on the filesystem.** This keeps inventory readable
while a processor module is powered off. The cache can publish inventory that no
longer matches the installed hardware, and there is no way to tell a stale
document from a current one after a module swap.

## Impacts

**API.** One new interface in `phosphor-dbus-interfaces`, `Inventory.Import`,
and backward compatible additions to `Item.Dimm`, `Connector.Port`,
`Decorator.Revision` and `Item.Tpm`. No existing interface changes meaning.

**Redfish.** `bmcweb` requires no change. Every interface in the mapping is one
it already consumes for `Processor`, `Memory`, `PCIeSlots` and
`TrustedComponent`.

**Configuration.** A developer opt-in feature per `architecture/optionality.md`:
disabled by default, and enabled per platform by a meson option in `pldm` for
the event handler and in `dbus-sensors` for `nvidia-cpu`.

**Performance.** The event poll reuses the existing per-terminus polling cycle
in `pldmd`. A full document is at most 65535 bytes per module.

### Organizational

- Does this proposal require a new repository? No. `nvidia-cpu` lives in
  `dbus-sensors`, which already carries vendor-specific daemons.
- Who will be the initial maintainer(s) of this repository? No new repository.
- Which repositories are expected to be modified to execute this design?
  - `dbus-sensors`: the `nvidia-cpu` daemon, its meson option and its systemd
    unit.
  - `pldm`: the OEM event handler.
  - `phosphor-dbus-interfaces`: the interface and additions listed above.
- Maintainers to add to the Gerrit review: the maintainers of `dbus-sensors`,
  `pldm` and `phosphor-dbus-interfaces`.

## Testing

Unit tests in `pldm` cover the OEM event handler without hardware: header
validation, a truncated buffer, a `payloadSize` disagreeing with the buffer,
multipart reassembly, a CRC32 mismatch discarding the event, and byte-for-byte
forwarding of the payload.

Unit tests in `dbus-sensors` cover schema validation, rejection of an invalid
document with existing objects left untouched, rejection of a document whose
`ProcessorModuleIndex` values disagree or whose index is owned by another TID,
normalization of an unmapped `PortProtocol`, the payload-to-property mapping,
and full replacement on a second call for the same module.

Integration testing replays a captured document through `Import` on a BMC with
no SatMC present, checking the published object tree and the resulting Redfish
output. On hardware, a module boot is verified by reading the Redfish resources
once `pldmd` has polled the inventory event.

CI gains unit tests in `pldm` and `dbus-sensors` only. The feature is disabled
by default, so existing CI targets are unaffected.
