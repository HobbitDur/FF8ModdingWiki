---
layout: default
parent: Field Opcodes
title: 0B4_MUSICCHANGE
nav_order: 181
permalink: /technical-reference/field/field-opcodes/0b4-musicchange/
---

# MUSICCHANGE: play the loaded music

Plays the music loaded by [MUSICLOAD](../0b5-musicload/) instead of the current one.

| | |
|---|---|
| **Opcode** | `0x0B4` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 578 times in 322 fields |

## Description

To change the music, use [MUSICLOAD](../0b5-musicload/), then one of these:

| Opcode | Effect |
|---|---|
| [MUSICCHANGE](../0b4-musicchange/) | Replaces the current music |
| [CROSSMUSIC](../0ba-crossmusic/) | Replaces it, with a given volume |
| [DUALMUSIC](../0bb-dualmusic/) | Plays it on top of the current music |
| [MUSICSKIP](../144-musicskip/), [CHOICEMUSIC](../135-choicemusic/), [MUSICREPLAY](../141-musicreplay/) | See their pages |

## Example

From `bcform1a`:

```
MUSICCHANGE
```

## Notes

-   Does nothing if no music is loaded.

## See also

[MUSICLOAD](../0b5-musicload/), [MUSICVOL](../0c0-musicvol/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICCHANGE` | 0x51F7F0 | Opcode handler |
| `PlayMusic_SdMusicPlay` | 0x46B510 | Plays a music |
