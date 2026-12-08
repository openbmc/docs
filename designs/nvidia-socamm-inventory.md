# NVIDIA CPU Inventory Support in pldm

Author: JY Voon <jvoon@nvidia.com>

Other contributors: None

Created: December 8, 2026

## Problem Description

Nvidia CPU reports SOCAMM inventory to the BMC as a JSON document carried in an
OEM PLDM platform event. `pldmd` receives the event but does not parse its
payload, so the inventory never reaches D-Bus and the corresponding Redfish
resources are empty.

`pldmd` needs to parse the JSON document and publish the decoded SOCAMM
inventory on the standard D-Bus inventory interfaces that `bmcweb` already
serves.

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
module's inventory as a JSON document. The handler validates each reassembled
document and publishes it as standard D-Bus inventory objects from `pldmd`,
which `bmcweb` reads through the paths it already uses.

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
               +------------------+  PollForPlatformEventMessage
               |      pldmd       | ----------------------------+
               | decode + publish | <---------------------------+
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
3. `pldmd` validates the document and publishes the D-Bus inventory objects.
4. `bmcweb` serves Redfish from those objects.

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

### How pldmd publishes the inventory information

The handler validates the four-byte header, checks that the buffer is at least
`4 + payloadSize` bytes, and parses the JSON text with the TID of the terminus
that sent the event.

A document is accepted or rejected as a whole. A document that fails schema
validation, whose `ProcessorModuleIndex` values disagree, or whose module index
is owned by another TID is logged and discarded, and the objects already
published for that module are left untouched. A later document for the same
module replaces that module's objects in full.

### D-Bus object model

`pldmd` publishes one object per inventory item, under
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

**Decode and publish in a separate daemon.** `pldmd` would pass each document
verbatim to a new daemon over a D-Bus method, and that daemon would own the
object model. This adds a process, a D-Bus interface used only for the handoff
and a second meson option, while the inventory still originates from and is
scoped by a PLDM terminus that `pldmd` already tracks.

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

**API.** Backward compatible additions to `Item.Dimm`, `Connector.Port`,
`Decorator.Revision` and `Item.Tpm` in `phosphor-dbus-interfaces`. No existing
interface changes meaning.

**Redfish.** `bmcweb` requires no change. Every interface in the mapping is one
it already consumes for `Processor`, `Memory`, `PCIeSlots` and
`TrustedComponent`.

**Configuration.** A developer opt-in feature per `architecture/optionality.md`:
disabled by default, and enabled per platform by a meson option in `pldm`.

**Performance.** The event poll reuses the existing per-terminus polling cycle
in `pldmd`. A full document is at most 65535 bytes per module.

### Organizational

- Does this proposal require a new repository? No.
- Who will be the initial maintainer(s) of this repository? No new repository.
- Which repositories are expected to be modified to execute this design?
  - `pldm`: the OEM event handler and the inventory objects it publishes.
  - `phosphor-dbus-interfaces`: the additions listed above.
- Maintainers to add to the Gerrit review: the maintainers of `pldm` and
  `phosphor-dbus-interfaces`.

## Testing

Unit tests in `pldm` cover the OEM event handler without hardware: header
validation, a truncated buffer, a `payloadSize` disagreeing with the buffer,
multipart reassembly and a CRC32 mismatch discarding the event. They also cover
schema validation, rejection of an invalid document with existing objects left
untouched, rejection of a document whose `ProcessorModuleIndex` values disagree
or whose index is owned by another TID, normalization of an unmapped
`PortProtocol`, the payload-to-property mapping, and full replacement on a
second document for the same module.

Integration testing injects a captured event into `pldmd` on a BMC with no SatMC
present, checking the published object tree and the resulting Redfish output. On
hardware, a module boot is verified by reading the Redfish resources once
`pldmd` has polled the inventory event.

CI gains unit tests in `pldm` only. The feature is disabled by default, so
existing CI targets are unaffected.
