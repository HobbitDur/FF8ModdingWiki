---
layout: default
parent: Field Opcodes
title: 0BE_LOADSYNC
nav_order: 191
permalink: /technical-reference/field/field-opcodes/0be-loadsync/
---

# LOADSYNC: wait for the loading

Does nothing on PC.

| | |
|---|---|
| **Opcode** | `0x0BE` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 36 times in 22 fields |

## Example

From `bcgate_1`:

```
LOADSYNC
```

## See also

[EFFECTLOAD](../0bd-effectload/), [MUSICLOAD](../0b5-musicload/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LOADSYNC` | 0x51F680 | Opcode handler |
