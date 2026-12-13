---
layout: default
parent: Field Opcodes
title: 0AA_FADEBLACK
nav_order: 171
permalink: /technical-reference/field/field-opcodes/0aa-fadeblack/
---

# FADEBLACK: black screen

Turns the screen black at once. There is no fade.

| | |
|---|---|
| **Opcode** | `0x0AA` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 141 times in 91 fields |

## Description

| Opcode | Effect |
|---|---|
| [FADEIN](../0a5-fadein/) | From black to the picture, in 16 frames |
| [FADEOUT](../0a6-fadeout/) | From the picture to black, in 32 frames |
| [FADEBLACK](../0aa-fadeblack/) | Black at once |
| [FADENONE](../0b6-fadenone/) | Picture at once |
| [DCOLADD](../0e9-dcoladd/), [DCOLSUB](../0ea-dcolsub/) | Colour at once |
| [TCOLADD](../0eb-tcoladd/), [TCOLSUB](../0ec-tcolsub/) | Colour, faded in |
| [FCOLADD](../0ed-fcoladd/), [FCOLSUB](../0ee-fcolsub/) | From one colour to another |

## Example

From `bccent1a`:

```
FADEBLACK
```

## See also

[FADENONE](../0b6-fadenone/), [FADEIN](../0a5-fadein/), [FADEOUT](../0a6-fadeout/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FADEBLACK` | 0x528D10 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
