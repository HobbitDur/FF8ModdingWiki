---
layout: default
parent: Field Opcodes
title: 0CA_SEPOSTRANS
nav_order: 203
permalink: /technical-reference/field/field-opcodes/0ca-sepostrans/
---

# SEPOSTRANS: fade the pan of a sound

Moves a sound effect to the left or to the right little by little.

| | |
|---|---|
| **Opcode** | `0x0CA` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 118 times in 36 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Channel** | Channel mask, one bit for each channel. [SESTOP](../0cd-sestop/) and the volume opcodes use the same value | `1` to `8192`, mostly `512`, `2`, `1` |
| Stack 2 | **Duration** | Number of frames | `0` to `800`, mostly `30`, `300`, `150` |
| Stack 3 (top) | **Pan** | Final pan: 0 left, 128 centre, 255 right | `0` to `255`, mostly `64`, `128`, `192` |

## Description

| | One channel | All channels |
|---|---|---|
| Volume | [SEVOL](../0c7-sevol/), [SEVOLTRANS](../0c8-sevoltrans/) | [ALLSEVOL](../0c3-allsevol/), [ALLSEVOLTRANS](../0c4-allsevoltrans/) |
| Pan | [SEPOS](../0c9-sepos/), [SEPOSTRANS](../0ca-sepostrans/) | [ALLSEPOS](../0c5-allsepos/), [ALLSEPOSTRANS](../0c6-allsepostrans/) |

## Example

From `gmcont1`:

```
PSHN_L 512  # Channel
PSHN_L 30   # Duration
PSHN_L 64   # Pan
SEPOSTRANS
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SEPOSTRANS` | 0x520150 | Opcode handler |
| `Sfx_SetPanTrans_Mask` | 0x46BE20 | Changes the pan |
