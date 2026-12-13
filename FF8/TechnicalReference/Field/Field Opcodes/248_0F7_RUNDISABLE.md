---
layout: default
parent: Field Opcodes
title: 0F7_RUNDISABLE
nav_order: 248
permalink: /technical-reference/field/field-opcodes/0f7-rundisable/
---

# RUNDISABLE: running off

Makes the player walk only.

| | |
|---|---|
| **Opcode** | `0x0F7` |
| **Category** | Player control |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 81 times in 67 fields |

## Example

From `bcform1a`:

```
RUNDISABLE
```

## See also

[RUNENABLE](../0f6-runenable/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RUNDISABLE` | 0x526170 | Opcode handler |
| `RUN_DISABLE` | 0x1CE4904 | 1 when the player can only walk |
