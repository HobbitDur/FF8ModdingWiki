---
layout: default
parent: Field Opcodes
title: 095_BGANIME
nav_order: 150
permalink: /technical-reference/field/field-opcodes/095-bganime/
---

# BGANIME: animate the background

Plays an animation of the background once, and waits for its end.

| | |
|---|---|
| **Opcode** | `0x095` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Waits until the animation ends |
| **Used by the game** | 629 times in 190 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **First state** | State shown first, from 0 | `0` to `39`, mostly `0`, `4`, `3` |
| Stack 2 (top) | **Last state** | State shown last. If it is lower than the first one, the animation plays backwards | `0` to `39`, mostly `0`, `4`, `7` |

## Description

Only for **background entities**, the ones that control animated parts of the background. A part is a set of tiles with several states, and only one state is drawn at a time.

| | Opcode |
|---|---|
| Draw one state | [BGDRAW](../099-bgdraw/) |
| Draw nothing | [BGOFF](../09a-bgoff/) |
| Play the states once | [BGANIME](../095-bganime/) (waits), [RBGANIME](../096-rbganime/) |
| Play them in a loop | [RBGANIMELOOP](../097-rbganimeloop/) |

## Example

From `ssblock1`:

```
PSHN_L 4  # First state
PSHN_L 7  # Last state
BGANIME
```

## See also

[BGANIMESPEED](../09b-bganimespeed/), [BGSHADE](../0d0-bgshade/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGANIME` | 0x520570 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
