---
layout: default
parent: Field Opcodes
title: 141_MUSICREPLAY
nav_order: 322
permalink: /technical-reference/field/field-opcodes/141-musicreplay/
---

# MUSICREPLAY: play the music again

Plays the last music of the field again, from the start.

| | |
|---|---|
| **Opcode** | `0x141` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | once, in `eaplane1` |

## Description

It does not need [MUSICLOAD](../0b5-musicload/): the data of the last music played is still in memory. Used after [MUSICSTOP](../0bf-musicstop/).

## Example

From `eaplane1`:

```
MUSICREPLAY
```

## See also

[MUSICLOAD](../0b5-musicload/), [MUSICCHANGE](../0b4-musicchange/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICREPLAY` | 0x51F880 | Opcode handler |
| `PlayMusic_SdMusicPlay` | 0x46B510 | Plays a music |
