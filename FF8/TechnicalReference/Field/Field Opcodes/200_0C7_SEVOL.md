---
layout: default
parent: Field Opcodes
title: 0C7_SEVOL
nav_order: 200
permalink: /technical-reference/field/field-opcodes/0c7-sevol/
---

# SEVOL: set the volume of a sound

Sets the volume of a sound effect.

| | |
|---|---|
| **Opcode** | `0x0C7` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 16 times in 13 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Channel** | Channel mask, one bit for each channel. [SESTOP](../0cd-sestop/) and the volume opcodes use the same value | `1`, `2`, `4`, `16384` |
| Stack 2 (top) | **Volume** | 0 to 127 | `0`, `30`, `80`, `127` |

## Description

| | One channel | All channels |
|---|---|---|
| Volume | [SEVOL](../0c7-sevol/), [SEVOLTRANS](../0c8-sevoltrans/) | [ALLSEVOL](../0c3-allsevol/), [ALLSEVOLTRANS](../0c4-allsevoltrans/) |
| Pan | [SEPOS](../0c9-sepos/), [SEPOSTRANS](../0ca-sepostrans/) | [ALLSEPOS](../0c5-allsepos/), [ALLSEPOSTRANS](../0c6-allsepostrans/) |

## Example

From `bgmast_5`:

```
PSHN_L 1    # Channel
PSHN_L 127  # Volume
SEVOL
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SEVOL` | 0x520080 | Opcode handler |
| `Sfx_SetVolume_Mask` | 0x46BD70 | Sets the volume |
