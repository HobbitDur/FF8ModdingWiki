---
layout: default
parent: Field Opcodes
title: 0FF_FACEDIRP
nav_order: 256
permalink: /technical-reference/field/field-opcodes/0ff-facedirp/
---

# FACEDIRP: look at a party member

Turns the head towards the head of a party member. The body does not move.

| | |
|---|---|
| **Opcode** | `0x0FF` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the head has turned |
| **Used by the game** | 23 times in 5 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Party slot** | 0, 1 or 2 | `0`, `1`, `2` |
| Stack 2 (top) | **Duration** | Number of frames | `15`, `20` |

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

From `tmkobo2`:

```
PSHN_L 1   # Party slot
PSHN_L 20  # Duration
FACEDIRP
```

## See also

[FACEDIRINIT](../107-facedirinit/), [FACEDIROFF](../101-facediroff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FACEDIRP` | 0x527D30 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
