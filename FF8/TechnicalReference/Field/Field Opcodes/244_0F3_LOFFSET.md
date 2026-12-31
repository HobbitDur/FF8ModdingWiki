---
layout: default
parent: Field Opcodes
title: 0F3_LOFFSET
nav_order: 244
permalink: /technical-reference/field/field-opcodes/0f3-loffset/
---

# LOFFSET: move the model offset

Moves the model offset from the last one to a new one, at constant speed.

| | |
|---|---|
| **Opcode** | `0x0F3` |
| **Category** | Model offset |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,083 times in 76 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | Final offset in world units | `-6836` to `3872` |
| Stack 2 | **Y** |  | `-8000` to `16160`, mostly `0`, `-3000`, `12000` |
| Stack 3 | **Z** |  | `-11000` to `8500` |
| Stack 4 (top) | **Duration** | Number of frames | `1` to `4500`, mostly `30`, `1`, `45` |

## Description

The script does not wait: use [OFFSETSYNC](../0f5-offsetsync/).

The offset only moves the picture of the model. The entity itself stays where it is: its collisions, its talk distance and [GETINFO](../066-getinfo/) do not change. Used for lifts, vehicles, and characters who float or sit.

| Movement | From the last offset | From a given offset |
|---|---|---|
| At once | [DOFFSET](../0f0-doffset/) | |
| Constant speed | [LOFFSET](../0f3-loffset/) | [LOFFSETS](../0f1-loffsets/) |
| Starts and ends slowly | [COFFSET](../0f4-coffset/) | [COFFSETS](../0f2-coffsets/) |

## Example

From `eccway11`:

```
PSHN_L 44    # X
PSHN_L 3000  # Y (made negative below)
CAL NEG
PSHN_L 752   # Z
PSHN_L 30    # Duration
LOFFSET
```

## Notes

-   It starts from the **final value** of the previous movement, even if that movement has not ended. The value set by [DOFFSET](../0f0-doffset/) does not count: after a `DOFFSET`, the model first jumps back to that final value.

## See also

[OFFSETSYNC](../0f5-offsetsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LOFFSET` | 0x525FF0 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Moves the offset every frame |
