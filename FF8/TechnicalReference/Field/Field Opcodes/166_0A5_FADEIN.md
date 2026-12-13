---
layout: default
parent: Field Opcodes
title: 0A5_FADEIN
nav_order: 166
permalink: /technical-reference/field/field-opcodes/0a5-fadein/
---

# FADEIN: fade in

Fades the screen from black to the picture, in 16 frames.

| | |
|---|---|
| **Opcode** | `0x0A5` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,320 times in 852 fields |

## Description

Nearly every field uses it, because the screen is black when a field loads. The script does not wait: use [FADESYNC](../0a7-fadesync/).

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
FADEIN
```

## See also

[FADEOUT](../0a6-fadeout/), [FADESYNC](../0a7-fadesync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FADEIN` | 0x5283B0 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
