---
layout: default
parent: Field Opcodes
title: 098_BGANIMESYNC
nav_order: 153
permalink: /technical-reference/field/field-opcodes/098-bganimesync/
---

# BGANIMESYNC: wait for the background animation

Waits until the animation of this background entity ends.

| | |
|---|---|
| **Opcode** | `0x098` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the animation ends |
| **Used by the game** | 26 times in 10 fields |

## Example

From `bg2f_1a`:

```
BGANIMESYNC
```

## See also

[RBGANIME](../096-rbganime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGANIMESYNC` | 0x520780 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
