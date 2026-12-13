---
layout: default
parent: Field Opcodes
title: 100_FACEDIRLIMIT
nav_order: 257
permalink: /technical-reference/field/field-opcodes/100-facedirlimit/
---

# FACEDIRLIMIT: limit the head movement

Sets how far the head of this entity can turn, so that it stays natural.

| | |
|---|---|
| **Opcode** | `0x100` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 31 times in 17 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X limit** | Largest angle around each axis, 256 for a full turn. 42 by default | `0`, `1`, `20`, `30`, `40`, `60`, `128`, `160` |
| Stack 2 | **Y limit** |  | `0`, `1`, `10`, `20`, `30`, `128`, `160` |
| Stack 3 (top) | **Z limit** |  | `0`, `1`, `10`, `20`, `25`, `30`, `160` |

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

From `bghall_3`:

```
PSHN_L 20     # X limit
PSHN_L 20     # Y limit
PSHN_L 30     # Z limit
FACEDIRLIMIT
```

## See also

[FACEDIR](../0fd-facedir/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FACEDIRLIMIT` | 0x528300 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
