---
layout: default
parent: Field Opcodes
title: 08F_LTURN
nav_order: 144
permalink: /technical-reference/field/field-opcodes/08f-lturn/
---

# LTURN: turn to an entity

Turns the entity towards another entity, at constant speed.

| | |
|---|---|
| **Opcode** | `0x08F` |
| **Category** | Facing |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the turn ends |
| **Used by the game** | 5 times in 4 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Entity** | ID of the entity to face, pushed with [PSHAC](../013-pshac/) | `0` (40% computed) |
| Stack 2 (top) | **Duration** | Length of the turn in frames | `5`, `10`, `20` |

## Description

The entity turns the short way. If it already faces the target, the script continues at once.

| | To an angle | To an entity | To a party member |
|---|---|---|---|
| Constant speed | [LTURNR](../082-lturnr/), [LTURNL](../083-lturnl/) | [LTURN](../08f-lturn/) | [PLTURN](../091-plturn/) |
| Starts and ends slowly | [CTURNR](../084-cturnr/), [CTURNL](../085-cturnl/) | [CTURN](../090-cturn/) | [PCTURN](../092-pcturn/) |

## Example

From `bvtr_5`:

```
PSHN_L 0   # Entity
PSHN_L 20  # Duration
LTURN
```

## See also

[DIRA](../054-dira/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LTURN` | 0x527590 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Turns the entities every frame |
