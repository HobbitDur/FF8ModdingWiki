---
layout: default
parent: Field Opcodes
title: 0ED_FCOLADD
nav_order: 238
permalink: /technical-reference/field/field-opcodes/0ed-fcoladd/
---

# FCOLADD: fade between two added colours

Goes little by little from one colour to another, added to the picture.

| | |
|---|---|
| **Opcode** | `0x0ED` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | pops 7 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 86 times in 27 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Red 1** | Start colour, 0 to 255 | `0` to `255`, mostly `0`, `255`, `128` |
| Stack 2 | **Green 1** |  | `0` to `255`, mostly `0`, `255`, `128` |
| Stack 3 | **Blue 1** |  | `0` to `255`, mostly `0`, `255`, `128` |
| Stack 4 | **Red 2** | Final colour, 0 to 255 | `0` to `255`, mostly `0`, `255`, `128` |
| Stack 5 | **Green 2** |  | `0` to `255`, mostly `0`, `255`, `128` |
| Stack 6 | **Blue 2** |  | `0` to `255`, mostly `0`, `255`, `128` |
| Stack 7 (top) | **Duration** | Number of frames | `0` to `180`, mostly `60`, `30`, `10` |

## Description

The script does not wait: use [COLSYNC](../0ef-colsync/).

| | Adds the colour: the screen gets brighter | Removes the colour: the screen gets darker |
|---|---|---|
| At once | [DCOLADD](../0e9-dcoladd/) | [DCOLSUB](../0ea-dcolsub/) |
| From the current colour to a new one | [TCOLADD](../0eb-tcoladd/) | [TCOLSUB](../0ec-tcolsub/) |
| From one colour to another | [FCOLADD](../0ed-fcoladd/) | [FCOLSUB](../0ee-fcolsub/) |

With the opcodes that add, 255, 255, 255 gives a white screen. With those that remove, it gives a black one. 0, 0, 0 is the normal picture. Removing only blue and some green gives an orange light.

## Example

From `gdsta1`:

```
PSHN_L 64   # Red 1
PSHN_L 64   # Green 1
PSHN_L 32   # Blue 1
PSHN_L 104  # Red 2
PSHN_L 104  # Green 2
PSHN_L 52   # Blue 2
PSHN_L 30   # Duration
FCOLADD
```

## See also

[COLSYNC](../0ef-colsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FCOLADD` | 0x5289D0 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
