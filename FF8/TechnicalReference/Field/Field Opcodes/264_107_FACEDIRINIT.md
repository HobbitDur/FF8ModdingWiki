---
layout: default
parent: Field Opcodes
title: 107_FACEDIRINIT
nav_order: 264
permalink: /technical-reference/field/field-opcodes/107-facedirinit/
---

# FACEDIRINIT: take control of the head

Prepares the head of this entity for the other head opcodes.

| | |
|---|---|
| **Opcode** | `0x107` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 110 times in 49 fields |

## Description

It reads the current position of the head in the animation, to start from there.

| | Waits | Does not wait |
|---|---|---|
| Look at a point | [FACEDIR](../0fd-facedir/) | [RFACEDIR](../10f-rfacedir/) |
| Look at an entity | [FACEDIRA](../0fe-facedira/) | [RFACEDIRA](../110-rfacedira/) |
| Look at a party member | [FACEDIRP](../0ff-facedirp/) | [RFACEDIRP](../111-rfacedirp/) |
| Turn the head by angles | [FACEDIRI](../108-facediri/) | [RFACEDIRI](../10e-rfacediri/) |
| Back to normal | [FACEDIROFF](../101-facediroff/) | [RFACEDIROFF](../112-rfacediroff/) |

Call [FACEDIRINIT](../107-facedirinit/) first. [FACEDIRLIMIT](../100-facedirlimit/) sets how far the head can turn.

## Example

From `bcform_1`:

```
FACEDIRINIT
```

## See also

[FACEDIR](../0fd-facedir/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FACEDIRINIT` | 0x528350 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
