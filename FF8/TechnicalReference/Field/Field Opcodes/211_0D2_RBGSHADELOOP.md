---
layout: default
parent: Field Opcodes
title: 0D2_RBGSHADELOOP
nav_order: 211
permalink: /technical-reference/field/field-opcodes/0d2-rbgshadeloop/
---

# RBGSHADELOOP: loop the colour of the background

Makes a part of the background go back and forth between two colours. Used for lights.

| | |
|---|---|
| **Opcode** | `0x0D2` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | pops 10 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 845 times in 308 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Duration 1 to 2** | Frames to go from colour 1 to colour 2 | `1` to `600` |
| Stack 2 | **Duration 2 to 1** | Frames to come back | `1` to `600` |
| Stack 3 | **Red 1** | First colour. 128 is the normal colour. Lower is darker, higher is brighter | `0` to `128`, mostly `126`, `128`, `100` |
| Stack 4 | **Green 1** |  | `0` to `128`, mostly `126`, `128`, `100` |
| Stack 5 | **Blue 1** |  | `0` to `128`, mostly `126`, `128`, `100` |
| Stack 6 | **Red 2** | Second colour | `0` to `128` |
| Stack 7 | **Green 2** |  | `0` to `128` |
| Stack 8 | **Blue 2** |  | `0` to `128` |
| Stack 9 | **Pause on 2** | Frames to stay on colour 2 | `1` to `600`, mostly `1`, `10`, `30` |
| Stack 10 (top) | **Pause on 1** | Frames to stay on colour 1 | `1` to `600`, mostly `1`, `10`, `30` |

## Description

The script does not wait. Use [BGSHADESTOP](../0d1-bgshadestop/) to stop it.

## Example

From `dohtl_1`:

```
PSHN_L 35     # Duration 1 to 2
PSHN_L 30     # Duration 2 to 1
PSHN_L 120    # Red 1
PSHN_L 120    # Green 1
PSHN_L 120    # Blue 1
PSHN_L 60     # Red 2
PSHN_L 60     # Green 2
PSHN_L 60     # Blue 2
PSHN_L 3      # Pause on 2
PSHN_L 1      # Pause on 1
RBGSHADELOOP
```

## See also

[BGSHADE](../0d0-bgshade/), [BGSHADESTOP](../0d1-bgshadestop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RBGSHADELOOP` | 0x5209A0 | Opcode handler |
| `Field_BGEntity_UpdateAnimAndShade` | 0x52AEF0 | Animates the background entities every frame |
| `Field_BG_BuildTileDrawList` | 0x475480 | Draws the tiles |
