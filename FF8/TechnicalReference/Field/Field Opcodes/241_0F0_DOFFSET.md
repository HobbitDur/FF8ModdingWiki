---
layout: default
parent: Field Opcodes
title: 0F0_DOFFSET
nav_order: 241
permalink: /technical-reference/field/field-opcodes/0f0-doffset/
---

# DOFFSET: set the model offset

Draws the model at a distance from the entity.

| | |
|---|---|
| **Opcode** | `0x0F0` |
| **Category** | Model offset |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 803 times in 237 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | Offset in world units | `-7300` to `16000`, mostly `0`, `116`, `-84` |
| Stack 2 | **Y** |  | `-5000` to `16000` |
| Stack 3 (top) | **Z** |  | `-3000` to `10000` |

## Description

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
DOFFSET
```

## See also

[LOFFSET](../0f3-loffset/), [COFFSET](../0f4-coffset/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DOFFSET` | 0x525DE0 | Opcode handler |
| `Field_Chara_UpdateEntitiesMotion` | 0x4789A0 | Moves the offset every frame |
