---
layout: default
parent: Field Opcodes
title: 0BA_CROSSMUSIC
nav_order: 187
permalink: /technical-reference/field/field-opcodes/0ba-crossmusic/
---

# CROSSMUSIC: play the loaded music, crossfaded

Plays the music loaded by [MUSICLOAD](../0b5-musicload/) instead of the current one, at a given volume.

| | |
|---|---|
| **Opcode** | `0x0BA` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 14 times in 13 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Volume** | 0 to 127 | `0`, `16`, `30`, `32`, `80`, `127` |
| Stack 2 (top) | **Duration** | Length of the crossfade. **Ignored on PC** | `30`, `60`, `90`, `120`, `150`, `255` |

## Description

On PC there is no crossfade: the old music stops at once.

To change the music, use [MUSICLOAD](../0b5-musicload/), then one of these:

| Opcode | Effect |
|---|---|
| [MUSICCHANGE](../0b4-musicchange/) | Replaces the current music |
| [CROSSMUSIC](../0ba-crossmusic/) | Replaces it, with a given volume |
| [DUALMUSIC](../0bb-dualmusic/) | Plays it on top of the current music |
| [MUSICSKIP](../144-musicskip/), [CHOICEMUSIC](../135-choicemusic/), [MUSICREPLAY](../141-musicreplay/) | See their pages |

## Example

From `bgroad_6`:

```
PSHN_L 127  # Volume
PSHN_L 90   # Duration
CROSSMUSIC
```

## Notes

-   Does nothing if no music is loaded.

## See also

[MUSICLOAD](../0b5-musicload/), [MUSICCHANGE](../0b4-musicchange/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CROSSMUSIC` | 0x51FA50 | Opcode handler |
| `PlayMusic_FromSingleton` | 0x46B850 | Plays a music |
