---
layout: default
parent: Field Opcodes
title: 169_DIRLOCK
nav_order: 362
permalink: /technical-reference/field/field-opcodes/169-dirlock/
---

# DIRLOCK: keep the same facing while moving

Chooses whether the entity turns towards where it goes.

| | |
|---|---|
| **Opcode** | `0x169` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2 times in 1 field |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Keep** | 1 keeps the current facing, 0 turns towards the target | always `1` |

## Description

This is the setting [CMOVE](../041-cmove/) uses. Every move opcode that waits sets it back to 0 at its end. Its original name is not in the executable: DIRLOCK follows the names of the other opcodes. Older documentation and tools call it UNKNOWN4.

## Example

From `rghatch1`:

```
PSHN_L 1  # Keep
DIRLOCK
```

## Notes

-   It was described as a movement without collisions. The engine only uses it to skip the rotation of the model.

## See also

[CMOVE](../041-cmove/), [RMOVE](../078-rmove/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DIRLOCK` | 0x526210 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Reads the setting |
