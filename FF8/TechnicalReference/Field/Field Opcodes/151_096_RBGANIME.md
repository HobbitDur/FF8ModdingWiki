---
layout: default
parent: Field Opcodes
title: 096_RBGANIME
nav_order: 151
permalink: /technical-reference/field/field-opcodes/096-rbganime/
---

# RBGANIME: start animating the background

Plays an animation of the background once. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x096` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 5 times in 3 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **First state** | State shown first, from 0 | always `0` |
| Stack 2 (top) | **Last state** | State shown last. If it is lower than the first one, the animation plays backwards | `7`, `15` |

## Description

Only for **background entities**, the ones that control animated parts of the background. A part is a set of tiles with several states, and only one state is drawn at a time.

| | Opcode |
|---|---|
| Draw one state | [BGDRAW](../099-bgdraw/) |
| Draw nothing | [BGOFF](../09a-bgoff/) |
| Play the states once | [BGANIME](../095-bganime/) (waits), [RBGANIME](../096-rbganime/) |
| Play them in a loop | [RBGANIMELOOP](../097-rbganimeloop/) |

## Example

From `tistud21`:

```
PSHN_L 0  # First state
PSHN_L 7  # Last state
RBGANIME
```

## See also

[BGANIMESYNC](../098-bganimesync/), [BGANIMESPEED](../09b-bganimespeed/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RBGANIME` | 0x520640 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
