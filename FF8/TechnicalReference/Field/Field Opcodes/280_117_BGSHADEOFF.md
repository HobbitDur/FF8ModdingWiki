---
layout: default
parent: Field Opcodes
title: 117_BGSHADEOFF
nav_order: 280
permalink: /technical-reference/field/field-opcodes/117-bgshadeoff/
---

# BGSHADEOFF: remove the colour change

Stops the colour change of this background entity and sets its colours to 0.

| | |
|---|---|
| **Opcode** | `0x117` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 7 times in 5 fields |

## Example

From `bggate_1`:

```
BGSHADEOFF
```

## See also

[BGSHADE](../0d0-bgshade/), [BGSHADESTOP](../0d1-bgshadestop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGSHADEOFF` | 0x520B00 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
