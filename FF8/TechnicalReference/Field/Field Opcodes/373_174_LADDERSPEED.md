---
layout: default
parent: Field Opcodes
title: 174_LADDERSPEED
nav_order: 373
permalink: /technical-reference/field/field-opcodes/174-ladderspeed/
---

# LADDERSPEED: set the climbing speed

Sets how fast entities climb ladders.

| | |
|---|---|
| **Opcode** | `0x174` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 3 times in 2 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Speed** | 28 by default. 4 is 1 world unit per frame, so 28 is 7 | `29`, `30` |

## Description

For [LADDERUP](../025-ladderup/), [LADDERDOWN](../026-ladderdown/), [LADDERUP2](../027-ladderup2/) and [LADDERDOWN2](../028-ladderdown2/). It goes back to 28 when a field starts. Its original name is not in the executable: LADDERSPEED follows the names of the other opcodes. Older documentation and tools call it UNKNOWN15.

## Example

From `bgmd2_4`:

```
PSHN_L 30  # Speed
LADDERSPEED
```

## Notes

-   It was described as the length of jumps, but [JUMP](../023-jump/) does not use it.

## See also

[LADDERUP2](../027-ladderup2/), [LADDERDOWN2](../028-ladderdown2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LADDERSPEED` | 0x5258D0 | Opcode handler |
| `FIELD_LADDER_CLIMB_SPEED` | 0x1CE490E | Climbing speed |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Uses it for the climbs |
