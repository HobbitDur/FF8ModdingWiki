---
layout: default
parent: Field Opcodes
title: 112_RFACEDIROFF
nav_order: 275
permalink: /technical-reference/field/field-opcodes/112-rfacediroff/
---

# RFACEDIROFF: start turning the head back

Turns the head back to the position given by the animation. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x112` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 14 times in 10 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Duration** | Number of frames | `10`, `15`, `18`, `20`, `30` |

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

From `bgkote_2`:

```
PSHN_L 10    # Duration
RFACEDIROFF
```

## See also

[RFACEDIRSYNC](../113-rfacedirsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RFACEDIROFF` | 0x528240 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
