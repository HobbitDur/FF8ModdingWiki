---
layout: default
parent: Field Opcodes
title: 0B1_FMOVEA
nav_order: 178
permalink: /technical-reference/field/field-opcodes/0b1-fmovea/
---

# FMOVEA: move to an entity, keeping the animation

Moves the entity to another entity. It faces the way it goes, but its animation does not change.

| | |
|---|---|
| **Opcode** | `0x0B1` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the entity arrives |
| **Used by the game** | 6 times in 5 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Entity** | ID of the entity to go to, pushed with [PSHAC](../013-pshac/) | entity IDs |
| Stack 2 (top) | **Stop distance** | The entity stops this far from the target, plus its own push radius. 0 goes to the exact point | `0`, `1`, `80`, `170` |

## Description

The target position is read again every frame.

| | Walk or run animation, faces its direction | Keeps its animation, faces its direction | Keeps its animation and facing |
|---|---|---|---|
| To a point | [MOVE](../03e-move/) | [FMOVE](../042-fmove/) | [CMOVE](../041-cmove/) |
| To an entity | [MOVEA](../03f-movea/) | [FMOVEA](../0b1-fmovea/) | |
| To a party member | [PMOVEA](../040-pmovea/) | [FMOVEP](../0b2-fmovep/) | |

Those starting with `R` ([RMOVE](../078-rmove/), [RMOVEA](../079-rmovea/), [RPMOVEA](../07a-rpmovea/), [RCMOVE](../07b-rcmove/), [RFMOVE](../07c-rfmove/)) do the same without waiting.

## Example

From `ggback1`:

```
PSHAC 0     # Entity
PSHN_L 170  # Stop distance
FMOVEA
```

## Notes

-   The stop distance was documented as a movement angle. The engine only uses it as a distance.

## See also

[MSPEED](../03d-mspeed/), [MOVESYNC](../07d-movesync/), [MOVECANCEL](../12b-movecancel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FMOVEA` | 0x523D70 | Opcode handler |
| `Field_Chara_SteerTowardTarget` | 0x479970 | Turns the entity towards its target and tells when it has arrived |
