---
layout: default
parent: Field Opcodes
title: 038_DISCJUMP
nav_order: 57
permalink: /technical-reference/field/field-opcodes/038-discjump/
---

# DISCJUMP: change disc and jump to a field

Asks for another disc, then loads a field.

| | |
|---|---|
| **Opcode** | `0x038` |
| **Category** | Map jumps |
| **Inline argument** | Triangle |
| **Stack** | pops 5 |
| **Script flow** | Never continues: the script stays here until the field unloads |
| **Used by the game** | 4 times in 2 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle to arrive on, in the destination field. `32767` means triangle 0, with the player placed at its centre | `20`, `33`, `42`, `32767` |
| Stack 1 (first pushed) | **Field** | Destination field ID, a 0-based line of `maplist` | `77`, `245`, `352`, `648` |
| Stack 2 | **X** | World X of the arrival point. `32767` means the centre of the triangle | `-686`, `-347`, `-87`, `257` |
| Stack 3 | **Y** | World Y of the arrival point | `-5449`, `-975`, `-248`, `540` |
| Stack 4 | **Unused** | Stored but never read on PC. Scripts give the height of the arrival point | `-193`, `0` |
| Stack 5 (top) | **Facing** | Direction of the player on arrival, 0 to 255, see [DIR](../052-dir/) | `0`, `64`, `128` |

## Description

Same values as [MAPJUMP3](../02a-mapjump3/), but the game goes through the disc change screen first. The menu is disabled.

## Example

From `testbl6`:

```
PSHN_L 352   # Field
PSHN_L 347   # X (made negative below)
CAL NEG
PSHN_L 975   # Y (made negative below)
CAL NEG
PSHN_L 193   # Unused (made negative below)
CAL NEG
PSHN_L 128   # Facing
DISCJUMP 33  # Triangle
```

## Notes

-   The game uses it three times in `testbl6` and once in the debug field `test`.
-   The demo scripts left in the field archive do not have this opcode: see [older formats](../../field-file-format/field-scripts/#older-formats). Their opcodes after `0x036` have numbers 2 lower.

## See also

[MAPJUMP3](../02a-mapjump3/), [DISC](../11f-disc/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DISCJUMP` | 0x521B70 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 6 asks for the disc change |
