---
layout: default
parent: Field Opcodes
title: 0C8_SEVOLTRANS
nav_order: 201
permalink: /technical-reference/field/field-opcodes/0c8-sevoltrans/
---

# SEVOLTRANS: fade the volume of a sound

Changes the volume of a sound effect little by little.

| | |
|---|---|
| **Opcode** | `0x0C8` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 524 times in 148 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Channel** | Channel mask, one bit for each channel. [SESTOP](../0cd-sestop/) and the volume opcodes use the same value | `1` to `16384`, mostly `8`, `1`, `2` |
| Stack 2 | **Duration** | Number of frames | `5` to `500`, mostly `30`, `240`, `60` |
| Stack 3 (top) | **Volume** | Final volume, 0 to 127 | `0` to `127`, mostly `0`, `10`, `127` |

## Description

| | One channel | All channels |
|---|---|---|
| Volume | [SEVOL](../0c7-sevol/), [SEVOLTRANS](../0c8-sevoltrans/) | [ALLSEVOL](../0c3-allsevol/), [ALLSEVOLTRANS](../0c4-allsevoltrans/) |
| Pan | [SEPOS](../0c9-sepos/), [SEPOSTRANS](../0ca-sepostrans/) | [ALLSEPOS](../0c5-allsepos/), [ALLSEPOSTRANS](../0c6-allsepostrans/) |

## Example

From `bgmdele4`:

```
PSHN_L 1    # Channel
PSHN_L 30   # Duration
PSHN_L 127  # Volume
SEVOLTRANS
```

## Notes

-   On PC the duration is doubled and cut to 8 bits: 128 frames or more wrap around to a shorter change.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SEVOLTRANS` | 0x5200C0 | Opcode handler |
| `Sfx_SetVolumeTrans_Mask` | 0x46BDA0 | Changes the volume |
