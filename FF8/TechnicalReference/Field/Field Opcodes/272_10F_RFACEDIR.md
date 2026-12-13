---
layout: default
parent: Field Opcodes
title: 10F_RFACEDIR
nav_order: 272
permalink: /technical-reference/field/field-opcodes/10f-rfacedir/
---

# RFACEDIR: start looking at a point

Turns the head towards a point. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x10F` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `glclub1` |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | World X coordinate | always `472` |
| Stack 2 | **Y** | World Y coordinate | always `-1596` |
| Stack 3 | **Z** | World Z coordinate (height) | always `0` |
| Stack 4 (top) | **Duration** | Number of frames | always `30` |

## Description

Use [RFACEDIRSYNC](../113-rfacedirsync/) to wait.

| | Waits | Does not wait |
|---|---|---|
| Look at a point | [FACEDIR](../0fd-facedir/) | [RFACEDIR](../10f-rfacedir/) |
| Look at an entity | [FACEDIRA](../0fe-facedira/) | [RFACEDIRA](../110-rfacedira/) |
| Look at a party member | [FACEDIRP](../0ff-facedirp/) | [RFACEDIRP](../111-rfacedirp/) |
| Turn the head by angles | [FACEDIRI](../108-facediri/) | [RFACEDIRI](../10e-rfacediri/) |
| Back to normal | [FACEDIROFF](../101-facediroff/) | [RFACEDIROFF](../112-rfacediroff/) |

Call [FACEDIRINIT](../107-facedirinit/) first. [FACEDIRLIMIT](../100-facedirlimit/) sets how far the head can turn.

## Example

From `glclub1`:

```
PSHN_L 472   # X
PSHN_L 1596  # Y (made negative below)
CAL NEG
PSHN_L 0     # Z
PSHN_L 30    # Duration
RFACEDIR
```

## See also

[FACEDIRINIT](../107-facedirinit/), [RFACEDIRSYNC](../113-rfacedirsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RFACEDIR` | 0x527FA0 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
