---
layout: default
parent: Field Opcodes
title: 0FE_FACEDIRA
nav_order: 255
permalink: /technical-reference/field/field-opcodes/0fe-facedira/
---

# FACEDIRA: look at an entity

Turns the head towards the head of another entity. The body does not move.

| | |
|---|---|
| **Opcode** | `0x0FE` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the head has turned |
| **Used by the game** | 177 times in 54 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Entity** | ID of the entity to look at, pushed with [PSHAC](../013-pshac/) | entity IDs |
| Stack 2 (top) | **Duration** | Number of frames | `1` to `60`, mostly `20`, `10`, `15` |

## Description

The target is read once, when the opcode starts.

| | Waits | Does not wait |
|---|---|---|
| Look at a point | [FACEDIR](../0fd-facedir/) | [RFACEDIR](../10f-rfacedir/) |
| Look at an entity | [FACEDIRA](../0fe-facedira/) | [RFACEDIRA](../110-rfacedira/) |
| Look at a party member | [FACEDIRP](../0ff-facedirp/) | [RFACEDIRP](../111-rfacedirp/) |
| Turn the head by angles | [FACEDIRI](../108-facediri/) | [RFACEDIRI](../10e-rfacediri/) |
| Back to normal | [FACEDIROFF](../101-facediroff/) | [RFACEDIROFF](../112-rfacediroff/) |

Call [FACEDIRINIT](../107-facedirinit/) first. [FACEDIRLIMIT](../100-facedirlimit/) sets how far the head can turn.

## Example

From `bvtr_2`:

```
PSHAC 0    # Entity
PSHN_L 20  # Duration
FACEDIRA
```

## See also

[FACEDIRINIT](../107-facedirinit/), [FACEDIROFF](../101-facediroff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FACEDIRA` | 0x527C30 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
