---
layout: default
parent: Field Opcodes
title: 144_MUSICSKIP
nav_order: 325
permalink: /technical-reference/field/field-opcodes/144-musicskip/
---

# MUSICSKIP: play the loaded music from a position

Plays the music loaded by [MUSICLOAD](../0b5-musicload/) from a given place, to continue a music in the next field.

| | |
|---|---|
| **Opcode** | `0x144` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 29 times in 19 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Position** | Place in the music, as given by [GETMUSICPOS](../16f-getmusicpos/) | `6`, `13`, `15`, `21`, `56` (45% computed) |

## Description

To change the music, use [MUSICLOAD](../0b5-musicload/), then one of these:

| Opcode | Effect |
|---|---|
| [MUSICCHANGE](../0b4-musicchange/) | Replaces the current music |
| [CROSSMUSIC](../0ba-crossmusic/) | Replaces it, with a given volume |
| [DUALMUSIC](../0bb-dualmusic/) | Plays it on top of the current music |
| [MUSICSKIP](../144-musicskip/), [CHOICEMUSIC](../135-choicemusic/), [MUSICREPLAY](../141-musicreplay/) | See their pages |

## Example

From `gggroen2`:

```
PSHN_L 15  # Position
MUSICSKIP
```

## Notes

-   On PC [GETMUSICPOS](../16f-getmusicpos/) always gives 0, so the music starts again from the beginning.
-   Does nothing if no music is loaded.

## See also

[GETMUSICPOS](../16f-getmusicpos/), [MUSICLOAD](../0b5-musicload/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICSKIP` | 0x51F900 | Opcode handler |
| `PlayMusic_FromSingletonData` | 0x46B890 | Plays the music |
