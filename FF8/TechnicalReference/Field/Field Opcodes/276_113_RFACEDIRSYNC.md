---
layout: default
parent: Field Opcodes
title: 113_RFACEDIRSYNC
nav_order: 276
permalink: /technical-reference/field/field-opcodes/113-rfacedirsync/
---

# RFACEDIRSYNC: wait for the head

Waits until the head has finished turning.

| | |
|---|---|
| **Opcode** | `0x113` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the head has turned |
| **Used by the game** | 17 times in 5 fields |

## Example

From `bgeat_2`:

```
RFACEDIRSYNC
```

## See also

[RFACEDIR](../10f-rfacedir/), [RFACEDIROFF](../112-rfacediroff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RFACEDIRSYNC` | 0x527AD0 | Opcode handler |
| `Field_Chara_SetModelPoseAndHeadLook` | 0x472B30 | Turns the head every frame |
