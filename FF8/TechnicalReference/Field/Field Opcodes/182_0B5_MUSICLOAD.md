---
layout: default
parent: Field Opcodes
title: 0B5_MUSICLOAD
nav_order: 182
permalink: /technical-reference/field/field-opcodes/0b5-musicload/
---

# MUSICLOAD: load a music

Loads a music, without playing it.

| | |
|---|---|
| **Opcode** | `0x0B5` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Waits until the music is loaded |
| **Used by the game** | 717 times in 343 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Music** | Music number | `0` to `128` |

## Description

To change the music, use [MUSICLOAD](../0b5-musicload/), then one of these:

| Opcode | Effect |
|---|---|
| [MUSICCHANGE](../0b4-musicchange/) | Replaces the current music |
| [CROSSMUSIC](../0ba-crossmusic/) | Replaces it, with a given volume |
| [DUALMUSIC](../0bb-dualmusic/) | Plays it on top of the current music |
| [MUSICSKIP](../144-musicskip/), [CHOICEMUSIC](../135-choicemusic/), [MUSICREPLAY](../141-musicreplay/) | See their pages |

Random battles are disabled until the music starts.

## Example

From `bcform1a`:

```
PSHN_L 59  # Music
MUSICLOAD
```

## Notes

-   If two musics are already playing ([DUALMUSIC](../0bb-dualmusic/)), nothing is loaded.

## See also

[MUSICCHANGE](../0b4-musicchange/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICLOAD` | 0x51F730 | Opcode handler |
| `Music_LoadTrackToSpareBuffer` | 0x52CD10 | Loads a music |
