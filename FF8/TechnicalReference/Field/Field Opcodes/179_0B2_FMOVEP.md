---
layout: default
parent: Field Opcodes
title: 0B2_FMOVEP
nav_order: 179
permalink: /technical-reference/field/field-opcodes/0b2-fmovep/
---

# FMOVEP: move to a party member, keeping the animation

Moves the entity to a party member. It faces the way it goes, but its animation does not change.

| | |
|---|---|
| **Opcode** | `0x0B2` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the entity arrives |
| **Used by the game** | 2 times in 1 field |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Party slot** | 0, 1 or 2 | – |
| Stack 2 (top) | **Stop distance** | The entity stops this far from the target, plus its own push radius. 0 goes to the exact point | – |

## Description

The target position is read again every frame.

| | Walk or run animation, faces its direction | Keeps its animation, faces its direction | Keeps its animation and facing |
|---|---|---|---|
| To a point | [MOVE](../03e-move/) | [FMOVE](../042-fmove/) | [CMOVE](../041-cmove/) |
| To an entity | [MOVEA](../03f-movea/) | [FMOVEA](../0b1-fmovea/) | |
| To a party member | [PMOVEA](../040-pmovea/) | [FMOVEP](../0b2-fmovep/) | |

Those starting with `R` ([RMOVE](../078-rmove/), [RMOVEA](../079-rmovea/), [RPMOVEA](../07a-rpmovea/), [RCMOVE](../07b-rcmove/), [RFMOVE](../07c-rfmove/)) do the same without waiting.

## Notes

-   The stop distance was documented as a movement angle. The engine only uses it as a distance.

## See also

[MSPEED](../03d-mspeed/), [MOVESYNC](../07d-movesync/), [MOVECANCEL](../12b-movecancel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FMOVEP` | 0x523ED0 | Opcode handler |
| `Field_Chara_SteerTowardTarget` | 0x479970 | Turns the entity towards its target and tells when it has arrived |
