---
layout: default
parent: Field Opcodes
title: 03F_MOVEA
nav_order: 64
permalink: /technical-reference/field/field-opcodes/03f-movea/
---

# MOVEA: move to an entity

Makes the entity walk or run to another entity, even if that one moves.

| | |
|---|---|
| **Opcode** | `0x03F` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the entity arrives |
| **Used by the game** | 108 times in 61 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Entity** | ID of the entity to go to, pushed with [PSHAC](../013-pshac/) | entity IDs |
| Stack 2 (top) | **Stop distance** | The entity stops this far from the target, plus its own push radius. 0 goes to the exact point | `0` to `1500` |

## Description

The target position is read again every frame.

| | Walk or run animation, faces its direction | Keeps its animation, faces its direction | Keeps its animation and facing |
|---|---|---|---|
| To a point | [MOVE](../03e-move/) | [FMOVE](../042-fmove/) | [CMOVE](../041-cmove/) |
| To an entity | [MOVEA](../03f-movea/) | [FMOVEA](../0b1-fmovea/) | |
| To a party member | [PMOVEA](../040-pmovea/) | [FMOVEP](../0b2-fmovep/) | |

Those starting with `R` ([RMOVE](../078-rmove/), [RMOVEA](../079-rmovea/), [RPMOVEA](../07a-rpmovea/), [RCMOVE](../07b-rcmove/), [RFMOVE](../07c-rfmove/)) do the same without waiting.

## Example

From `bgeat_1`:

```
PSHAC 0     # Entity
PSHN_L 200  # Stop distance
MOVEA
```

## Notes

-   The stop distance was documented as a movement angle. The engine only uses it as a distance.

## See also

[MSPEED](../03d-mspeed/), [MOVESYNC](../07d-movesync/), [MOVECANCEL](../12b-movecancel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MOVEA` | 0x523640 | Opcode handler |
| `Field_Chara_SteerTowardTarget` | 0x479970 | Turns the entity towards its target and tells when it has arrived |
