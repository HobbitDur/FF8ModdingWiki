---
layout: default
parent: Field Opcodes
title: 097_RBGANIMELOOP
nav_order: 152
permalink: /technical-reference/field/field-opcodes/097-rbganimeloop/
---

# RBGANIMELOOP: loop an animation of the background

Repeats an animation of the background. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x097` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 330 times in 171 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **First state** | State shown first, from 0 | `0` to `12`, mostly `0`, `6`, `7` |
| Stack 2 (top) | **Last state** | State shown last. If it is lower than the first one, the animation plays backwards | `0` to `35` |

## Description

Only for **background entities**, the ones that control animated parts of the background. A part is a set of tiles with several states, and only one state is drawn at a time.

| | Opcode |
|---|---|
| Draw one state | [BGDRAW](../099-bgdraw/) |
| Draw nothing | [BGOFF](../09a-bgoff/) |
| Play the states once | [BGANIME](../095-bganime/) (waits), [RBGANIME](../096-rbganime/) |
| Play them in a loop | [RBGANIMELOOP](../097-rbganimeloop/) |

## Example

From `glprefr2`:

```
PSHN_L 2      # First state
PSHN_L 7      # Last state
RBGANIMELOOP
```

## Notes

-   The executable spells it `RGBANIMELOOP`.

## See also

[BGANIMESPEED](../09b-bganimespeed/), [BGOFF](../09a-bgoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RGBANIMELOOP` | 0x5206E0 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
