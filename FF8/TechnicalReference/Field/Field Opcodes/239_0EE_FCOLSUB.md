---
layout: default
parent: Field Opcodes
title: 0EE_FCOLSUB
nav_order: 239
permalink: /technical-reference/field/field-opcodes/0ee-fcolsub/
---

# FCOLSUB: fade between two removed colours

Goes little by little from one colour to another, removed from the picture. This is the usual way to fade to black and back.

| | |
|---|---|
| **Opcode** | `0x0EE` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | pops 7 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 373 times in 167 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Red 1** | Start colour, 0 to 255 | `0` to `255`, mostly `0`, `255`, `80` |
| Stack 2 | **Green 1** |  | `0` to `255`, mostly `0`, `255`, `80` |
| Stack 3 | **Blue 1** |  | `0` to `255`, mostly `0`, `255`, `80` |
| Stack 4 | **Red 2** | Final colour, 0 to 255 | `0` to `255`, mostly `255`, `0`, `20` |
| Stack 5 | **Green 2** |  | `0` to `255`, mostly `255`, `0`, `40` |
| Stack 6 | **Blue 2** |  | `0` to `255`, mostly `255`, `0`, `80` |
| Stack 7 (top) | **Duration** | Number of frames | `1` to `600`, mostly `30`, `60`, `120` |

## Description

From 0, 0, 0 to 255, 255, 255 the screen goes black. The other way round, the picture comes back. The script does not wait: use [COLSYNC](../0ef-colsync/).

| | Adds the colour: the screen gets brighter | Removes the colour: the screen gets darker |
|---|---|---|
| At once | [DCOLADD](../0e9-dcoladd/) | [DCOLSUB](../0ea-dcolsub/) |
| From the current colour to a new one | [TCOLADD](../0eb-tcoladd/) | [TCOLSUB](../0ec-tcolsub/) |
| From one colour to another | [FCOLADD](../0ed-fcoladd/) | [FCOLSUB](../0ee-fcolsub/) |

With the opcodes that add, 255, 255, 255 gives a white screen. With those that remove, it gives a black one. 0, 0, 0 is the normal picture. Removing only blue and some green gives an orange light.

## Example

From `gmden1`:

```
PSHN_L 255  # Red 1
PSHN_L 255  # Green 1
PSHN_L 255  # Blue 1
PSHN_L 20   # Red 2
PSHN_L 40   # Green 2
PSHN_L 80   # Blue 2
PSHN_L 60   # Duration
FCOLSUB
```

## See also

[COLSYNC](../0ef-colsync/), [FADEOUT](../0a6-fadeout/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FCOLSUB` | 0x528B20 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
