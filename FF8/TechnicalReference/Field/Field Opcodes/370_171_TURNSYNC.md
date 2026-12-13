---
layout: default
parent: Field Opcodes
title: 171_TURNSYNC
nav_order: 370
permalink: /technical-reference/field/field-opcodes/171-turnsync/
---

# TURNSYNC: wait for the turn

Waits until the entity has finished turning.

| | |
|---|---|
| **Opcode** | `0x171` |
| **Category** | Facing |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the turn ends |
| **Used by the game** | 4 times in 3 fields |

## Description

Used after [RPCTURN](../170-rpcturn/). Its original name is not in the executable: TURNSYNC follows the names of the other opcodes. Older documentation and tools call it UNKNOWN12.

## Example

From `bgmd3_1`:

```
TURNSYNC
```

## See also

[RPCTURN](../170-rpcturn/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_TURNSYNC` | 0x527AB0 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Turns the entities every frame |
