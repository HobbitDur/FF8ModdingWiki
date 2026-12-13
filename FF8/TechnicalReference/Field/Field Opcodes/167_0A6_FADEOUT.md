---
layout: default
parent: Field Opcodes
title: 0A6_FADEOUT
nav_order: 167
permalink: /technical-reference/field/field-opcodes/0a6-fadeout/
---

# FADEOUT: fade out

Fades the screen to black, in 32 frames.

| | |
|---|---|
| **Opcode** | `0x0A6` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 64 times in 36 fields |

## Description

The script does not wait: use [FADESYNC](../0a7-fadesync/). The screen then stays black.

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

From `bcgate1a`:

```
FADEOUT
```

## See also

[FADEIN](../0a5-fadein/), [FADESYNC](../0a7-fadesync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FADEOUT` | 0x528490 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
