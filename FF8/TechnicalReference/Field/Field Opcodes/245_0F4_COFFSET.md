---
layout: default
parent: Field Opcodes
title: 0F4_COFFSET
nav_order: 245
permalink: /technical-reference/field/field-opcodes/0f4-coffset/
---

# COFFSET: move the model offset

Moves the model offset from the last one to a new one, starting and ending slowly.

| | |
|---|---|
| **Opcode** | `0x0F4` |
| **Category** | Model offset |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2,271 times in 22 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | Final offset in world units | `-500` to `1428`, mostly `0`, `-84`, `1428` |
| Stack 2 | **Y** |  | `-2840` to `3972`, mostly `0`, `3972`, `-2840` |
| Stack 3 | **Z** |  | `-200` to `1850`, mostly `0`, `50`, `752` |
| Stack 4 (top) | **Duration** | Number of frames | `15` to `200`, mostly `20`, `30`, `15` |

## Description

The script does not wait: use [OFFSETSYNC](../0f5-offsetsync/).

The offset only moves the picture of the model. The entity itself stays where it is: its collisions, its talk distance and [GETINFO](../066-getinfo/) do not change. Used for lifts, vehicles, and characters who float or sit.

| Movement | From the last offset | From a given offset |
|---|---|---|
| At once | [DOFFSET](../0f0-doffset/) | |
| Constant speed | [LOFFSET](../0f3-loffset/) | [LOFFSETS](../0f1-loffsets/) |
| Starts and ends slowly | [COFFSET](../0f4-coffset/) | [COFFSETS](../0f2-coffsets/) |

## Example

From `ecopen4`:

```
PSHN_L 84    # X (made negative below)
CAL NEG
PSHN_L 3972  # Y
PSHN_L 40    # Z
PSHN_L 45    # Duration
COFFSET
```

## Notes

-   It starts from the **final value** of the previous movement, even if that movement has not ended. The value set by [DOFFSET](../0f0-doffset/) does not count: after a `DOFFSET`, the model first jumps back to that final value.

## See also

[OFFSETSYNC](../0f5-offsetsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_COFFSET` | 0x5260A0 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Moves the offset every frame |
