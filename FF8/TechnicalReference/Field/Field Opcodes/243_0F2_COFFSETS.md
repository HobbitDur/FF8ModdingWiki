---
layout: default
parent: Field Opcodes
title: 0F2_COFFSETS
nav_order: 243
permalink: /technical-reference/field/field-opcodes/0f2-coffsets/
---

# COFFSETS: move the model offset from a point

Moves the model offset from one value to another, starting and ending slowly.

| | |
|---|---|
| **Opcode** | `0x0F2` |
| **Category** | Model offset |
| **Inline argument** | none |
| **Stack** | pops 7 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,086 times in 54 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X1** | Start offset in world units | `-5500` to `3872`, mostly `0`, `-84`, `3500` |
| Stack 2 | **Y1** |  | `-3500` to `8000`, mostly `0`, `3972`, `3348` |
| Stack 3 | **Z1** |  | `-1644` to `2000`, mostly `0`, `752`, `40` |
| Stack 4 | **X2** | Final offset | `-248` to `280`, mostly `0`, `-100`, `10` |
| Stack 5 | **Y2** |  | `-4200` to `2100`, mostly `0`, `1312`, `-4200` |
| Stack 6 | **Z2** |  | `-4000` to `3180`, mostly `0`, `50`, `802` |
| Stack 7 (top) | **Duration** | Number of frames | `5` to `120`, mostly `20`, `30`, `15` |

## Description

The script does not wait: use [OFFSETSYNC](../0f5-offsetsync/).

The offset only moves the picture of the model. The entity itself stays where it is: its collisions, its talk distance and [GETINFO](../066-getinfo/) do not change. Used for lifts, vehicles, and characters who float or sit.

| Movement | From the last offset | From a given offset |
|---|---|---|
| At once | [DOFFSET](../0f0-doffset/) | |
| Constant speed | [LOFFSET](../0f3-loffset/) | [LOFFSETS](../0f1-loffsets/) |
| Starts and ends slowly | [COFFSET](../0f4-coffset/) | [COFFSETS](../0f2-coffsets/) |

## Example

From `gnroom4`:

```
PSHN_L 20  # X1 (made negative below)
CAL NEG
PSHN_L 5   # Y1
PSHN_L 30  # Z1
PSHN_L 5   # X2
PSHN_L 10  # Y2 (made negative below)
CAL NEG
PSHN_L 25  # Z2
PSHN_L 18  # Duration
COFFSETS
```

## See also

[OFFSETSYNC](../0f5-offsetsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_COFFSETS` | 0x525F30 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Moves the offset every frame |
