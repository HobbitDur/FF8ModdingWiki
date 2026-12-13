---
layout: default
parent: Field Opcodes
title: 0B6_FADENONE
nav_order: 183
permalink: /technical-reference/field/field-opcodes/0b6-fadenone/
---

# FADENONE: no fade

Shows the picture at once and removes any fade or colour.

| | |
|---|---|
| **Opcode** | `0x0B6` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 58 times in 49 fields |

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

From `bdin4`:

```
FADENONE
```

## See also

[FADEBLACK](../0aa-fadeblack/), [FADEIN](../0a5-fadein/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FADENONE` | 0x528CE0 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
