---
layout: default
parent: Field Opcodes
title: 0F6_RUNENABLE
nav_order: 247
permalink: /technical-reference/field/field-opcodes/0f6-runenable/
---

# RUNENABLE: running on

Lets the player run again.

| | |
|---|---|
| **Opcode** | `0x0F6` |
| **Category** | Player control |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 18 times in 16 fields |

## Example

From `bcform1a`:

```
RUNENABLE
```

## See also

[RUNDISABLE](../0f7-rundisable/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RUNENABLE` | 0x526180 | Opcode handler |
| `RUN_DISABLE` | 0x1CE4904 | 1 when the player can only walk |
