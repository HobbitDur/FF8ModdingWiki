---
layout: default
parent: Field Opcodes
title: 058_TALKOFF
nav_order: 89
permalink: /technical-reference/field/field-opcodes/058-talkoff/
---

# TALKOFF: talk off

Prevents the player from talking to this entity.

| | |
|---|---|
| **Opcode** | `0x058` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 704 times in 150 fields |

## Example

From `bccent1a`:

```
TALKOFF
```

## See also

[TALKON](../057-talkon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_TALKOFF` | 0x51EBD0 | Opcode handler |
