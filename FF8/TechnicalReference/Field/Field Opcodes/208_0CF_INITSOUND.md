---
layout: default
parent: Field Opcodes
title: 0CF_INITSOUND
nav_order: 208
permalink: /technical-reference/field/field-opcodes/0cf-initsound/
---

# INITSOUND: reset the sound

Stops every sound effect and puts all volumes and pans back to normal.

| | |
|---|---|
| **Opcode** | `0x0CF` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 75 times in 53 fields |

## Description

The volume of the musics and sound effects is set to 127 and the pan to the centre. The musics keep playing.

## Example

From `bccent1a`:

```
INITSOUND
```

## See also

[SESTOP](../0cd-sestop/), [MUSICSTOP](../0bf-musicstop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_INITSOUND` | 0x51F690 | Opcode handler |
