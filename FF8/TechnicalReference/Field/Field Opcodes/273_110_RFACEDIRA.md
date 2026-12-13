---
layout: default
parent: Field Opcodes
title: 110_RFACEDIRA
nav_order: 273
permalink: /technical-reference/field/field-opcodes/110-rfacedira/
---

# RFACEDIRA: start looking at an entity

Turns the head towards the head of another entity. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x110` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2 times in 2 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Entity** | ID of the entity to look at, pushed with [PSHAC](../013-pshac/) | entity IDs |
| Stack 2 (top) | **Duration** | Number of frames | `10`, `15` |

## Description

The target is read once, when the opcode starts. Use [RFACEDIRSYNC](../113-rfacedirsync/) to wait.

| | Waits | Does not wait |
|---|---|---|
| Look at a point | [FACEDIR](../0fd-facedir/) | [RFACEDIR](../10f-rfacedir/) |
| Look at an entity | [FACEDIRA](../0fe-facedira/) | [RFACEDIRA](../110-rfacedira/) |
| Look at a party member | [FACEDIRP](../0ff-facedirp/) | [RFACEDIRP](../111-rfacedirp/) |
| Turn the head by angles | [FACEDIRI](../108-facediri/) | [RFACEDIRI](../10e-rfacediri/) |
| Back to normal | [FACEDIROFF](../101-facediroff/) | [RFACEDIROFF](../112-rfacediroff/) |

Call [FACEDIRINIT](../107-facedirinit/) first. [FACEDIRLIMIT](../100-facedirlimit/) sets how far the head can turn.

## Example

From `bgeat_2`:

```
PSHAC 20   # Entity
PSHN_L 15  # Duration
RFACEDIRA
```

## See also

[FACEDIRINIT](../107-facedirinit/), [RFACEDIRSYNC](../113-rfacedirsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RFACEDIRA` | 0x528030 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
