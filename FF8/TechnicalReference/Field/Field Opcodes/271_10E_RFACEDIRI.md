---
layout: default
parent: Field Opcodes
title: 10E_RFACEDIRI
nav_order: 271
permalink: /technical-reference/field/field-opcodes/10e-rfacediri/
---

# RFACEDIRI: start turning the head by angles

Turns the head to given angles. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x10E` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X angle** | Angles of the head, 256 for a full turn | – |
| Stack 2 | **Y angle** |  | – |
| Stack 3 | **Z angle** |  | – |
| Stack 4 (top) | **Duration** | Number of frames | – |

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

## See also

[FACEDIRINIT](../107-facedirinit/), [RFACEDIRSYNC](../113-rfacedirsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RFACEDIRI` | 0x527F10 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
