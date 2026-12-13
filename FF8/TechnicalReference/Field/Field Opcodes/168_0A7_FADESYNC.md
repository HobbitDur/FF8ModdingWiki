---
layout: default
parent: Field Opcodes
title: 0A7_FADESYNC
nav_order: 168
permalink: /technical-reference/field/field-opcodes/0a7-fadesync/
---

# FADESYNC: wait for the fade

Waits until [FADEIN](../0a5-fadein/) or [FADEOUT](../0a6-fadeout/) has finished.

| | |
|---|---|
| **Opcode** | `0x0A7` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the fade ends |
| **Used by the game** | 157 times in 83 fields |

## Example

From `bcgate1a`:

```
FADESYNC
```

## Notes

-   For the colour opcodes such as [FCOLSUB](../0ee-fcolsub/), use [COLSYNC](../0ef-colsync/).

## See also

[FADEIN](../0a5-fadein/), [FADEOUT](../0a6-fadeout/), [COLSYNC](../0ef-colsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FADESYNC` | 0x528CA0 | Opcode handler |
| `Field_BG_UpdateScreenFade` | 0x47B980 | Draws the fade every frame |
| `FIELD_FADE_STATE` | 0x1CE4868 | Current fade |
