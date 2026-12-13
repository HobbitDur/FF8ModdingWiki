---
layout: default
parent: Field Opcodes
title: 16F_GETMUSICPOS
nav_order: 368
permalink: /technical-reference/field/field-opcodes/16f-getmusicpos/
---

# GETMUSICPOS: get the position of the music

Gives the current place in the music. On PC the result is always 0.

| | |
|---|---|
| **Opcode** | `0x16F` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Result** | registers 0 and 1: always 0 on PC |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 7 times in 7 fields |

## Description

Scripts call it just before a map jump and give the result to [MUSICSKIP](../144-musicskip/) in the next field. Its original name is not in the executable: GETMUSICPOS follows the names of the other opcodes. Older documentation and tools call it UNKNOWN10.

## Example

From `bg2f_3`:

```
GETMUSICPOS
```

## See also

[MUSICSKIP](../144-musicskip/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_GETMUSICPOS` | 0x51FC40 | Opcode handler |
| `return_0` | 0x46C040 | Empty function on PC |
