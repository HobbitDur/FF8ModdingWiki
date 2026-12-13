---
layout: default
parent: Field Opcodes
title: 0BB_DUALMUSIC
nav_order: 188
permalink: /technical-reference/field/field-opcodes/0bb-dualmusic/
---

# DUALMUSIC: play a second music

Plays the music loaded by [MUSICLOAD](../0b5-musicload/) on top of the current one.

| | |
|---|---|
| **Opcode** | `0x0BB` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 18 times in 14 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Volume** | 0 to 127 | `0`, `10`, `15`, `60`, `80`, `127` |

## Description

It becomes channel 1 of [MUSICVOL](../0c0-musicvol/) and [MUSICSTOP](../0bf-musicstop/).

To change the music, use [MUSICLOAD](../0b5-musicload/), then one of these:

| Opcode | Effect |
|---|---|
| [MUSICCHANGE](../0b4-musicchange/) | Replaces the current music |
| [CROSSMUSIC](../0ba-crossmusic/) | Replaces it, with a given volume |
| [DUALMUSIC](../0bb-dualmusic/) | Plays it on top of the current music |
| [MUSICSKIP](../144-musicskip/), [CHOICEMUSIC](../135-choicemusic/), [MUSICREPLAY](../141-musicreplay/) | See their pages |

## Example

From `bcport_2`:

```
PSHN_L 127  # Volume
DUALMUSIC
```

## Notes

-   Does nothing if no music is loaded.

## See also

[MUSICLOAD](../0b5-musicload/), [MUSICSTOP](../0bf-musicstop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DUALMUSIC` | 0x51FB00 | Opcode handler |
| `PlayMusic_SecondChannel` | 0x46B870 | Plays the second music |
