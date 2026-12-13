---
layout: default
parent: Field Opcodes
title: 09B_BGANIMESPEED
nav_order: 156
permalink: /technical-reference/field/field-opcodes/09b-bganimespeed/
---

# BGANIMESPEED: set the speed of the background

Sets how long each state of a background animation stays on the screen.

| | |
|---|---|
| **Opcode** | `0x09B` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 931 times in 341 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Delay** | Number of frames for each state. Higher is slower | `1` to `18000`, mostly `2`, `1`, `3` |

## Example

From `bg2f_1`:

```
PSHN_L 2      # Delay
BGANIMESPEED
```

## See also

[BGANIME](../095-bganime/), [RBGANIMELOOP](../097-rbganimeloop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGANIMESPEED` | 0x520850 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
