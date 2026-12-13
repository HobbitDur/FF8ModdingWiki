---
layout: default
parent: Field Opcodes
title: 07B_RCMOVE
nav_order: 124
permalink: /technical-reference/field/field-opcodes/07b-rcmove/
---

# RCMOVE: start sliding to a point

Moves the entity to a point without changing its animation or the direction it faces. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x07B` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 60 times in 35 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | World X coordinate | `-7748` to `5224` (13% computed) |
| Stack 2 | **Y** | World Y coordinate | `-17485` to `8103` (13% computed) |
| Stack 3 | **Z** | World Z coordinate (height) | `-999` to `8341`, mostly `0`, `8341`, `-82` (13% computed) |
| Stack 4 (top) | **Stop distance** | The entity stops this far from the target, plus its own push radius. 0 goes to the exact point | `0`, `3` |

## Description

Use [MOVESYNC](../07d-movesync/) to wait for the arrival.

| | Walk or run animation, faces its direction | Keeps its animation, faces its direction | Keeps its animation and facing |
|---|---|---|---|
| To a point | [MOVE](../03e-move/) | [FMOVE](../042-fmove/) | [CMOVE](../041-cmove/) |
| To an entity | [MOVEA](../03f-movea/) | [FMOVEA](../0b1-fmovea/) | |
| To a party member | [PMOVEA](../040-pmovea/) | [FMOVEP](../0b2-fmovep/) | |

Those starting with `R` ([RMOVE](../078-rmove/), [RMOVEA](../079-rmovea/), [RPMOVEA](../07a-rpmovea/), [RCMOVE](../07b-rcmove/), [RFMOVE](../07c-rfmove/)) do the same without waiting.

## Example

From `bg2f_3`:

```
PSHN_L 4796  # X (made negative below)
CAL NEG
PSHN_L 4523  # Y (made negative below)
CAL NEG
PSHN_L 8341  # Z
PSHN_L 0     # Stop distance
RCMOVE
```

## Notes

-   The stop distance was documented as a movement angle. The engine only uses it as a distance.

## See also

[CMOVE](../041-cmove/), [MSPEED](../03d-mspeed/), [MOVESYNC](../07d-movesync/), [MOVECANCEL](../12b-movecancel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RCMOVE` | 0x524490 | Opcode handler |
| `Field_Chara_SteerTowardTarget` | 0x479970 | Turns the entity towards its target and tells when it has arrived |
