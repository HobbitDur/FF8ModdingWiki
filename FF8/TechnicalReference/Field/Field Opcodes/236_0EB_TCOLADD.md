---
layout: default
parent: Field Opcodes
title: 0EB_TCOLADD
nav_order: 236
permalink: /technical-reference/field/field-opcodes/0eb-tcoladd/
---

# TCOLADD: change to an added colour

Goes little by little from the current colour of the screen to a new one, which is added to the picture.

| | |
|---|---|
| **Opcode** | `0x0EB` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 62 times in 10 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Red** | Final colour, 0 to 255 | `0` to `255`, mostly `0`, `255`, `150` |
| Stack 2 | **Green** |  | `0`, `30`, `150`, `160`, `200`, `250`, `255` |
| Stack 3 | **Blue** |  | `0` to `255`, mostly `0`, `255`, `150` |
| Stack 4 (top) | **Duration** | Number of frames | `1` to `240`, mostly `60`, `4`, `10` |

## Description

The script does not wait: use [COLSYNC](../0ef-colsync/).

| | Adds the colour: the screen gets brighter | Removes the colour: the screen gets darker |
|---|---|---|
| At once | [DCOLADD](../0e9-dcoladd/) | [DCOLSUB](../0ea-dcolsub/) |
| From the current colour to a new one | [TCOLADD](../0eb-tcoladd/) | [TCOLSUB](../0ec-tcolsub/) |
| From one colour to another | [FCOLADD](../0ed-fcoladd/) | [FCOLSUB](../0ee-fcolsub/) |

With the opcodes that add, 255, 255, 255 gives a white screen. With those that remove, it gives a black one. 0, 0, 0 is the normal picture. Removing only blue and some green gives an orange light.

## Example

From `fehall1`:

```
PSHN_L 100  # Red
PSHN_L 255  # Green
PSHN_L 100  # Blue
PSHN_L 120  # Duration
TCOLADD
```

## See also

[COLSYNC](../0ef-colsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_TCOLADD` | 0x528770 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
