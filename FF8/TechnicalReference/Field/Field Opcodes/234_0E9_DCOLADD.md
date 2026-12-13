---
layout: default
parent: Field Opcodes
title: 0E9_DCOLADD
nav_order: 234
permalink: /technical-reference/field/field-opcodes/0e9-dcoladd/
---

# DCOLADD: add a colour

Adds a colour to the whole screen at once.

| | |
|---|---|
| **Opcode** | `0x0E9` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 52 times in 18 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Red** | 0 to 255 | `0`, `50`, `64`, `100`, `160`, `200`, `255` |
| Stack 2 | **Green** |  | `0`, `64`, `160`, `200`, `255` |
| Stack 3 (top) | **Blue** |  | `0`, `32`, `50`, `100`, `160`, `200`, `255` |

## Description

| | Adds the colour: the screen gets brighter | Removes the colour: the screen gets darker |
|---|---|---|
| At once | [DCOLADD](../0e9-dcoladd/) | [DCOLSUB](../0ea-dcolsub/) |
| From the current colour to a new one | [TCOLADD](../0eb-tcoladd/) | [TCOLSUB](../0ec-tcolsub/) |
| From one colour to another | [FCOLADD](../0ed-fcoladd/) | [FCOLSUB](../0ee-fcolsub/) |

With the opcodes that add, 255, 255, 255 gives a white screen. With those that remove, it gives a black one. 0, 0, 0 is the normal picture. Removing only blue and some green gives an orange light.

## Example

From `rgcock4`:

```
PSHN_L 100  # Red
PSHN_L 255  # Green
PSHN_L 100  # Blue
DCOLADD
```

## See also

[FADENONE](../0b6-fadenone/), [TCOLADD](../0eb-tcoladd/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DCOLADD` | 0x528570 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
