---
layout: default
parent: Field Opcodes
title: 0D1_BGSHADESTOP
nav_order: 210
permalink: /technical-reference/field/field-opcodes/0d1-bgshadestop/
---

# BGSHADESTOP: stop the colour change

Stops the colour change of this background entity.

| | |
|---|---|
| **Opcode** | `0x0D1` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 11 times in 2 fields |

## Example

From `gmden1`:

```
BGSHADESTOP
```

## See also

[RBGSHADELOOP](../0d2-rbgshadeloop/), [BGSHADEOFF](../117-bgshadeoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGSHADESTOP` | 0x520AD0 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
