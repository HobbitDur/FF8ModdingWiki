---
layout: default
parent: Field Opcodes
title: 0FD_FACEDIR
nav_order: 254
permalink: /technical-reference/field/field-opcodes/0fd-facedir/
---

# FACEDIR: look at a point

Turns the head towards a point. The body does not move.

| | |
|---|---|
| **Opcode** | `0x0FD` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Waits until the head has turned |
| **Used by the game** | 49 times in 22 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | World X coordinate | `-5861` to `2176` |
| Stack 2 | **Y** | World Y coordinate | `-3478` to `1400` |
| Stack 3 | **Z** | World Z coordinate (height) | `-100` to `4200` |
| Stack 4 (top) | **Duration** | Number of frames | `15`, `20`, `25`, `30`, `40`, `50`, `60`, `80` |

## Description

| | Waits | Does not wait |
|---|---|---|
| Look at a point | [FACEDIR](../0fd-facedir/) | [RFACEDIR](../10f-rfacedir/) |
| Look at an entity | [FACEDIRA](../0fe-facedira/) | [RFACEDIRA](../110-rfacedira/) |
| Look at a party member | [FACEDIRP](../0ff-facedirp/) | [RFACEDIRP](../111-rfacedirp/) |
| Turn the head by angles | [FACEDIRI](../108-facediri/) | [RFACEDIRI](../10e-rfacediri/) |
| Back to normal | [FACEDIROFF](../101-facediroff/) | [RFACEDIROFF](../112-rfacediroff/) |

Call [FACEDIRINIT](../107-facedirinit/) first. [FACEDIRLIMIT](../100-facedirlimit/) sets how far the head can turn.

## Example

From `glhtr1`:

```
PSHN_L 203  # X (made negative below)
CAL NEG
PSHN_L 507  # Y (made negative below)
CAL NEG
PSHN_L 200  # Z
PSHN_L 15   # Duration
FACEDIR
```

## See also

[FACEDIRINIT](../107-facedirinit/), [FACEDIROFF](../101-facediroff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FACEDIR` | 0x527B90 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
