---
layout: default
parent: Field Opcodes
title: 07A_RPMOVEA
nav_order: 123
permalink: /technical-reference/field/field-opcodes/07a-rpmovea/
---

# RPMOVEA: start moving to a party member

Makes the entity walk or run to where a party member stands. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x07A` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 45 times in 7 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Party slot** | 0, 1 or 2 | `0`, `1` |
| Stack 2 (top) | **Stop distance** | The entity stops this far from the target, plus its own push radius. 0 goes to the exact point | `16`, `100`, `128`, `200` |

## Description

The target position is read once. If the party member moves, the entity still goes to the old place. Use [MOVESYNC](../07d-movesync/) to wait for the arrival.

| | Walk or run animation, faces its direction | Keeps its animation, faces its direction | Keeps its animation and facing |
|---|---|---|---|
| To a point | [MOVE](../03e-move/) | [FMOVE](../042-fmove/) | [CMOVE](../041-cmove/) |
| To an entity | [MOVEA](../03f-movea/) | [FMOVEA](../0b1-fmovea/) | |
| To a party member | [PMOVEA](../040-pmovea/) | [FMOVEP](../0b2-fmovep/) | |

Those starting with `R` ([RMOVE](../078-rmove/), [RMOVEA](../079-rmovea/), [RPMOVEA](../07a-rpmovea/), [RCMOVE](../07b-rcmove/), [RFMOVE](../07c-rfmove/)) do the same without waiting.

## Example

From `esview1`:

```
PSHN_L 1    # Party slot
PSHN_L 200  # Stop distance
RPMOVEA
```

## Notes

-   The stop distance was documented as a movement angle. The engine only uses it as a distance.

## See also

[PMOVEA](../040-pmovea/), [MSPEED](../03d-mspeed/), [MOVESYNC](../07d-movesync/), [MOVECANCEL](../12b-movecancel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RPMOVEA` | 0x524310 | Opcode handler |
| `Field_Chara_SteerTowardTarget` | 0x479970 | Turns the entity towards its target and tells when it has arrived |
