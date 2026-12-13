---
layout: default
parent: Field Opcodes
title: 0D0_BGSHADE
nav_order: 209
permalink: /technical-reference/field/field-opcodes/0d0-bgshade/
---

# BGSHADE: fade the colour of the background

Changes the colour of a part of the background from one to another, and waits.

| | |
|---|---|
| **Opcode** | `0x0D0` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | pops 7 |
| **Script flow** | Waits until the fade ends |
| **Used by the game** | 891 times in 116 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Duration** | Number of frames | `1` to `1600`, mostly `1`, `20`, `15` |
| Stack 2 | **Red 1** | Start colour. 128 is the normal colour. Lower is darker, higher is brighter | `0` to `191`, mostly `128`, `0`, `126` |
| Stack 3 | **Green 1** |  | `0` to `128`, mostly `128`, `0`, `126` |
| Stack 4 | **Blue 1** |  | `0` to `141`, mostly `128`, `0`, `126` |
| Stack 5 | **Red 2** | End colour | `0` to `191`, mostly `0`, `128`, `64` |
| Stack 6 | **Green 2** |  | `0` to `128`, mostly `0`, `128`, `64` |
| Stack 7 (top) | **Blue 2** |  | `0` to `141`, mostly `0`, `128`, `64` |

## Example

From `bgroom_6`:

```
PSHN_L 30   # Duration
PSHN_L 128  # Red 1
PSHN_L 128  # Green 1
PSHN_L 128  # Blue 1
PSHN_L 65   # Red 2
PSHN_L 93   # Green 2
PSHN_L 141  # Blue 2
BGSHADE
```

## See also

[RBGSHADELOOP](../0d2-rbgshadeloop/), [BGSHADEOFF](../117-bgshadeoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGSHADE` | 0x5208B0 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
