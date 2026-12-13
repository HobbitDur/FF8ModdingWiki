---
layout: default
parent: Field Opcodes
title: 101_FACEDIROFF
nav_order: 258
permalink: /technical-reference/field/field-opcodes/101-facediroff/
---

# FACEDIROFF: head back to normal

Turns the head back to the position given by the animation.

| | |
|---|---|
| **Opcode** | `0x101` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Waits until the head has turned |
| **Used by the game** | 149 times in 50 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Duration** | Number of frames | `5` to `60`, mostly `10`, `20`, `15` |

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

From `bg2f_4`:

```
PSHN_L 10   # Duration
FACEDIROFF
```

## See also

[FACEDIR](../0fd-facedir/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FACEDIROFF` | 0x527E40 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
