---
layout: default
parent: Field Opcodes
title: 0E4_PREMAPJUMP
nav_order: 229
permalink: /technical-reference/field/field-opcodes/0e4-premapjump/
---

# PREMAPJUMP: declare an exit

Tells the engine where an exit made by a script leads, without jumping. It has no effect on PC.

| | |
|---|---|
| **Opcode** | `0x0E4` |
| **Category** | Map jumps |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 790 times in 252 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Field** | Destination field ID | `0` to `8341` |
| Stack 2 | **X** | Where the exit is | `-10079` to `16886` (11% computed) |
| Stack 3 | **Y** |  | `-32242` to `14968` |
| Stack 4 (top) | **Z** |  | `-8032` to `14146`, mostly `0`, `-8`, `8341` |

## Description

It fills the first free record of the [gateway table]({{ site.baseurl }}/technical-reference/field/field-file-format/field-gateways/) in memory:

| Gateway value | Written value |
|---|---|
| Point 1 of the exit line | X, Y, Z |
| Destination triangle | -1, so the gateway never fires |
| Destination field | Field |
| Destination field of the next record | `0x7FFF`, the new end of the table |

Every frame the engine looks for the gateway nearest to the player and stores its field ID, but nothing on PC reads that value. It was probably meant to read the next field from the disc ahead of time.

Where the declared fields lead, in the scripts of the game:

| Destination | Uses |
|---|---|
| Same as a map jump of the same entity | 702 |
| Same as a map jump of another entity | 45 |
| Below 72 (world map, as for a gateway) | 38 |
| Neither | 5 |

## Example

From `gnroad2`:

```
PSHN_L 784  # Field
PSHN_L 522  # X
PSHN_L 699  # Y
PSHN_L 8    # Z (made negative below)
CAL NEG
PREMAPJUMP
```

## Notes

-   The table holds 12 gateways and the end is not checked. If the gateways of the field plus the executed `PREMAPJUMP` go above 12, other data is overwritten. The most the game reaches is 10 (`feart1f1` and `bghall_1`).
-   The records last until the field unloads.

## See also

[MAPJUMP3](../02a-mapjump3/), [MAPJUMP0](../05c-mapjump0/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PREMAPJUMP` | 0x521960 | Opcode handler |
| `Field_Collision_FindNearestGatewayDest` | 0x47BD20 | Looks for the nearest gateway |
| `Field_Collision_CheckGatewayCrossing` | 0x477980 | Fires gateways, skips triangle -1 |
| `FIELD_NEAREST_GATEWAY_FIELD_ID` | 0x1CDC6E8 | Written and never read |
| `FIELD_INF_DATA_PTR` | 0x1CDC744 | Pointer to the loaded `.inf` |
