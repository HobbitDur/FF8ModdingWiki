---
layout: default
parent: Field Opcodes
title: 0F1_LOFFSETS
nav_order: 242
permalink: /technical-reference/field/field-opcodes/0f1-loffsets/
---

# LOFFSETS: move the model offset from a point

Moves the model offset from one value to another, at constant speed.

| | |
|---|---|
| **Opcode** | `0x0F1` |
| **Category** | Model offset |
| **Inline argument** | none |
| **Stack** | pops 7 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,507 times in 81 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X1** | Start offset in world units | `-7300` to `16000`, mostly `0`, `116`, `16000` (5% computed) |
| Stack 2 | **Y1** |  | `-5000` to `16000`, mostly `0`, `2948`, `-832` |
| Stack 3 | **Z1** |  | `-3000` to `3650`, mostly `0`, `5`, `836` (5% computed) |
| Stack 4 | **X2** | Final offset | `-7300` to `16000`, mostly `0`, `-30`, `16000` (5% computed) |
| Stack 5 | **Y2** |  | `-5000` to `16000`, mostly `0`, `15000`, `24` |
| Stack 6 | **Z2** |  | `-3000` to `4000`, mostly `0`, `5`, `50` |
| Stack 7 (top) | **Duration** | Number of frames | `1` to `3000`, mostly `1`, `60`, `30` |

## Description

The script does not wait: use [OFFSETSYNC](../0f5-offsetsync/).

The offset only moves the picture of the model. The entity itself stays where it is: its collisions, its talk distance and [GETINFO](../066-getinfo/) do not change. Used for lifts, vehicles, and characters who float or sit.

| Movement | From the last offset | From a given offset |
|---|---|---|
| At once | [DOFFSET](../0f0-doffset/) | |
| Constant speed | [LOFFSET](../0f3-loffset/) | [LOFFSETS](../0f1-loffsets/) |
| Starts and ends slowly | [COFFSET](../0f4-coffset/) | [COFFSETS](../0f2-coffsets/) |

## Example

From `doport_1`:

```
PSHN_L 904   # X1
PSHN_L 1084  # Y1
PSHN_L 348   # Z1 (made negative below)
CAL NEG
PSHN_L 1116  # X2
PSHN_L 1476  # Y2
PSHN_L 364   # Z2 (made negative below)
CAL NEG
PSHN_L 1     # Duration
LOFFSETS
```

## See also

[OFFSETSYNC](../0f5-offsetsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LOFFSETS` | 0x525E70 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Moves the offset every frame |
