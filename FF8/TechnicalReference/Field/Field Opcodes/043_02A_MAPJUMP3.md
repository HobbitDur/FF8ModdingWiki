---
layout: default
parent: Field Opcodes
title: 02A_MAPJUMP3
nav_order: 43
permalink: /technical-reference/field/field-opcodes/02a-mapjump3/
---

# MAPJUMP3: jump to a field, with a height

Leaves the field and loads another one. The height it takes is ignored.

| | |
|---|---|
| **Opcode** | `0x02A` |
| **Category** | Map jumps |
| **Inline argument** | Triangle |
| **Stack** | pops 5 |
| **Script flow** | Never continues: the script stays here until the field unloads |
| **Used by the game** | 1,447 times in 350 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle to arrive on, in the destination field. `32767` means triangle 0, with the player placed at its centre | `0` to `454` |
| Stack 1 (first pushed) | **Field** | Destination field ID, a 0-based line of `maplist` | `78` to `973` |
| Stack 2 | **X** | World X of the arrival point. `32767` means the centre of the triangle | `-9438` to `23005` |
| Stack 3 | **Y** | World Y of the arrival point | `-31474` to `20686` |
| Stack 4 | **Unused** | Stored but never read on PC. Scripts give the height of the arrival point | `-8037` to `19559` |
| Stack 5 (top) | **Facing** | Direction of the player on arrival, 0 to 255, see [DIR](../052-dir/) | `0` to `1049`, mostly `128`, `0`, `64` |

## Description

Same as [MAPJUMP](../029-mapjump/) with one more value, which the PC version never uses: the height is always computed from the triangle.

## Example

From `gnroad1`:

```
PSHN_L 784   # Field
PSHN_L 5     # X
PSHN_L 600   # Y (made negative below)
CAL NEG
PSHN_L 8     # Unused (made negative below)
CAL NEG
PSHN_L 128   # Facing
MAPJUMP3 46  # Triangle
```

## Notes

-   Nothing placed after this opcode runs.
-   It always loads a field. Field IDs below 72 are world map entries and do not lead to the world map here: use [WORLDMAPJUMP](../10d-worldmapjump/). See [Field IDs below 102]({{ site.baseurl }}/technical-reference/field/field-jump/#field-ids-below-102).

## See also

[MAPJUMP](../029-mapjump/), [MAPJUMP0](../05c-mapjump0/), [DISCJUMP](../038-discjump/), [WORLDMAPJUMP](../10d-worldmapjump/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MAPJUMP3` | 0x521AC0 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 1 asks for another field |
| `Field_Walkmesh_PlaceEntitiesOnLoad` | 0x477C90 | Places the player in the new field |
