---
layout: default
parent: Field Opcodes
title: 021_EFFECTPLAY2
nav_order: 34
permalink: /technical-reference/field/field-opcodes/021-effectplay2/
---

# EFFECTPLAY2: play a sound of the field

Plays a sound effect from the sound list of the field.

| | |
|---|---|
| **Opcode** | `0x021` |
| **Category** | Sound effects |
| **Inline argument** | Sound |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 3,972 times in 479 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Sound** | Index in the [.sfx list]({{ site.baseurl }}/technical-reference/field/field-file-format/sound-ids/) of the field, from 0 | `0` to `321`, mostly `0`, `1`, `2` |
| Stack 1 (first pushed) | **Volume** | 0 to 127 | `0` to `127`, mostly `127`, `100`, `30` |
| Stack 2 | **Pan** | 0 left, 128 centre, 255 right | `40` to `224`, mostly `128`, `127`, `64` |
| Stack 3 (top) | **Channel** | Channel mask: one bit for each channel (1, 2, 4, 8...). [SESTOP](../0cd-sestop/) uses the same value | `0` to `2097152`, mostly `1`, `16384`, `2` |

## Description

The index is checked against the number of sounds of the field. An invalid one plays nothing and the script continues.

## Example

From `bcform1a`:

```
PSHN_L 127     # Volume
PSHN_L 128     # Pan
PSHN_L 1       # Channel
EFFECTPLAY2 0  # Sound
```

## See also

[EFFECTPLAY](../0bc-effectplay/), [SESTOP](../0cd-sestop/), [SEVOL](../0c7-sevol/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_EFFECTPLAY2` | 0x51FF00 | Opcode handler |
| `SFX_DATA` | 0x1CE4BFC | Sound list of the field |
| `PlayWorldSound` | 0x46B2A0 | Plays the sound |
