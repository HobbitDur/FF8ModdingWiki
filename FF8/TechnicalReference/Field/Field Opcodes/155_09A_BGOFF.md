---
layout: default
parent: Field Opcodes
title: 09A_BGOFF
nav_order: 155
permalink: /technical-reference/field/field-opcodes/09a-bgoff/
---

# BGOFF: hide a part of the background

Stops drawing this part of the background.

| | |
|---|---|
| **Opcode** | `0x09A` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,570 times in 366 fields |

## Description

Only for **background entities**, the ones that control animated parts of the background. A part is a set of tiles with several states, and only one state is drawn at a time.

| | Opcode |
|---|---|
| Draw one state | [BGDRAW](../099-bgdraw/) |
| Draw nothing | [BGOFF](../09a-bgoff/) |
| Play the states once | [BGANIME](../095-bganime/) (waits), [RBGANIME](../096-rbganime/) |
| Play them in a loop | [RBGANIMELOOP](../097-rbganimeloop/) |

## Example

From `bccent1a`:

```
BGOFF
```

## See also

[BGDRAW](../099-bgdraw/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGOFF` | 0x520800 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
