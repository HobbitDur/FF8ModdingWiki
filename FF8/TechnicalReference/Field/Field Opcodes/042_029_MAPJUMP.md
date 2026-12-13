---
layout: default
parent: Field Opcodes
title: 029_MAPJUMP
nav_order: 42
permalink: /technical-reference/field/field-opcodes/029-mapjump/
---

# MAPJUMP: jump to a field

Leaves the field and loads another one.

| | |
|---|---|
| **Opcode** | `0x029` |
| **Category** | Map jumps |
| **Inline argument** | Triangle |
| **Stack** | pops 4 |
| **Script flow** | Never continues: the script stays here until the field unloads |
| **Used by the game** | 390 times in 91 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle to arrive on, in the destination field. `32767` means triangle 0, with the player placed at its centre | `0` to `32767` |
| Stack 1 (first pushed) | **Field** | Destination field ID, a 0-based line of `maplist` | `67` to `945` |
| Stack 2 | **X** | World X of the arrival point. `32767` means the centre of the triangle | `-8741` to `4061` |
| Stack 3 | **Y** | World Y of the arrival point | `-31653` to `20151` |
| Stack 4 (top) | **Facing** | Direction of the player on arrival, 0 to 255, see [DIR](../052-dir/) | `-2283` to `6367`, mostly `0`, `128`, `192` |

## Description

The height of the arrival point is computed from the triangle. The values are those a walked exit takes from its [gateway]({{ site.baseurl }}/technical-reference/field/field-file-format/field-gateways/).

## Example

From `glwater2`:

```
PSHN_L 763   # Field
PSHN_L 287   # X (made negative below)
CAL NEG
PSHN_L 2357  # Y (made negative below)
CAL NEG
PSHN_L 128   # Facing
MAPJUMP 70   # Triangle
```

## Notes

-   Nothing placed after this opcode runs.
-   It always loads a field. Field IDs below 72 are world map entries and do not lead to the world map here: use [WORLDMAPJUMP](../10d-worldmapjump/). See [Field IDs below 102]({{ site.baseurl }}/technical-reference/field/field-jump/#field-ids-below-102).

## See also

[MAPJUMP3](../02a-mapjump3/), [MAPJUMP0](../05c-mapjump0/), [DISCJUMP](../038-discjump/), [WORLDMAPJUMP](../10d-worldmapjump/), [PREMAPJUMP](../0e4-premapjump/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MAPJUMP` | 0x521A20 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 1 asks for another field |
| `Field_Walkmesh_PlaceEntitiesOnLoad` | 0x477C90 | Places the player in the new field |
