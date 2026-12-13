---
layout: default
parent: Field Opcodes
title: 07C_RFMOVE
nav_order: 125
permalink: /technical-reference/field/field-opcodes/07c-rfmove/
---

# RFMOVE: start moving to a point, keeping the animation

Moves the entity to a point. It faces the way it goes, but its animation does not change. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x07C` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 100 times in 33 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | World X coordinate | `-11000` to `4635` (6% computed) |
| Stack 2 | **Y** | World Y coordinate | `-9347` to `3515` |
| Stack 3 | **Z** | World Z coordinate (height) | `-1250` to `8341` |
| Stack 4 (top) | **Stop distance** | The entity stops this far from the target, plus its own push radius. 0 goes to the exact point | `0`, `120`, `200` |

## Description

Use [MOVESYNC](../07d-movesync/) to wait for the arrival.

| | Walk or run animation, faces its direction | Keeps its animation, faces its direction | Keeps its animation and facing |
|---|---|---|---|
| To a point | [MOVE](../03e-move/) | [FMOVE](../042-fmove/) | [CMOVE](../041-cmove/) |
| To an entity | [MOVEA](../03f-movea/) | [FMOVEA](../0b1-fmovea/) | |
| To a party member | [PMOVEA](../040-pmovea/) | [FMOVEP](../0b2-fmovep/) | |

Those starting with `R` ([RMOVE](../078-rmove/), [RMOVEA](../079-rmovea/), [RPMOVEA](../07a-rpmovea/), [RCMOVE](../07b-rcmove/), [RFMOVE](../07c-rfmove/)) do the same without waiting.

## Example

From `bgsecr_2`:

```
PSHN_L 726  # X (made negative below)
CAL NEG
PSHN_L 77   # Y
PSHN_L 166  # Z (made negative below)
CAL NEG
PSHN_L 120  # Stop distance
RFMOVE
```

## Notes

-   The stop distance was documented as a movement angle. The engine only uses it as a distance.

## See also

[FMOVE](../042-fmove/), [MSPEED](../03d-mspeed/), [MOVESYNC](../07d-movesync/), [MOVECANCEL](../12b-movecancel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RFMOVE` | 0x524550 | Opcode handler |
| `Field_Chara_SteerTowardTarget` | 0x479970 | Turns the entity towards its target and tells when it has arrived |
