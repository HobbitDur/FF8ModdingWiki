---
layout: default
parent: Field Opcodes
title: 16F_UNKNOWN10
nav_order: 368
permalink: /technical-reference/field/field-opcodes/16f-unknown10/
---

# UNKNOWN10: get the position of the music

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

Scripts call it just before a map jump and give the result to [MUSICSKIP](../144-musicskip/) in the next field. Its original name is not in the executable.

## Example

From `bg2f_3`:

```
UNKNOWN10
```

## See also

[MUSICSKIP](../144-musicskip/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_UNKNOWN10_music_position_stub` | 0x51FC40 | Opcode handler |
| `return_0` | 0x46C040 | Empty function on PC |
