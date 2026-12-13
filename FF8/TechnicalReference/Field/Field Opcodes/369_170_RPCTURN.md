---
layout: default
parent: Field Opcodes
title: 170_RPCTURN
nav_order: 369
permalink: /technical-reference/field/field-opcodes/170-rpcturn/
---

# RPCTURN: start turning to a party member

Turns the entity towards a party member, starting and ending slowly. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x170` |
| **Category** | Facing |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 4 times in 3 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Party slot** | 0, 1 or 2 | `0`, `1` |
| Stack 2 (top) | **Duration** | Length of the turn in frames | `30`, `45`, `50` |

## Description

This is [PCTURN](../092-pcturn/) without the wait. Use [TURNSYNC](../171-turnsync/) to wait. Its original name is not in the executable: RPCTURN follows the names of the other opcodes. Older documentation and tools call it UNKNOWN11.

## Example

From `bgmdele4`:

```
PSHN_L 1   # Party slot
PSHN_L 30  # Duration
RPCTURN
```

## See also

[PCTURN](../092-pcturn/), [TURNSYNC](../171-turnsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RPCTURN` | 0x5279B0 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Turns the entities every frame |
