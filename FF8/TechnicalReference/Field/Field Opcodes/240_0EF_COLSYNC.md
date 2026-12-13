---
layout: default
parent: Field Opcodes
title: 0EF_COLSYNC
nav_order: 240
permalink: /technical-reference/field/field-opcodes/0ef-colsync/
---

# COLSYNC: wait for the colour

Waits until the colour change of the screen ends.

| | |
|---|---|
| **Opcode** | `0x0EF` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the colour change ends |
| **Used by the game** | 546 times in 186 fields |

## Description

For [TCOLADD](../0eb-tcoladd/), [TCOLSUB](../0ec-tcolsub/), [FCOLADD](../0ed-fcoladd/) and [FCOLSUB](../0ee-fcolsub/). After [FADEIN](../0a5-fadein/) and [FADEOUT](../0a6-fadeout/), use [FADESYNC](../0a7-fadesync/).

## Example

From `bccent_1`:

```
COLSYNC
```

## See also

[FADESYNC](../0a7-fadesync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_COLSYNC` | 0x528C70 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
