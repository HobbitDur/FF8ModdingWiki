---
layout: default
parent: Field Opcodes
title: 108_FACEDIRI
nav_order: 265
permalink: /technical-reference/field/field-opcodes/108-facediri/
---

# FACEDIRI: turn the head by angles

Turns the head to given angles. The body does not move.

| | |
|---|---|
| **Opcode** | `0x108` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Waits until the head has turned |
| **Used by the game** | 2 times in 1 field |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X angle** | Angles of the head, 256 for a full turn | always `0` |
| Stack 2 | **Y angle** |  | always `0` |
| Stack 3 | **Z angle** |  | `-30`, `30` |
| Stack 4 (top) | **Duration** | Number of frames | always `30` |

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

From `bgryo2_1`:

```
PSHN_L 0   # X angle
PSHN_L 0   # Y angle
PSHN_L 30  # Z angle (made negative below)
CAL NEG
PSHN_L 30  # Duration
FACEDIRI
```

## See also

[FACEDIRINIT](../107-facedirinit/), [FACEDIROFF](../101-facediroff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FACEDIRI` | 0x527AF0 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
