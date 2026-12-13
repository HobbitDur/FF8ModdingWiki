---
layout: default
parent: Field Opcodes
title: 0C0_MUSICVOL
nav_order: 193
permalink: /technical-reference/field/field-opcodes/0c0-musicvol/
---

# MUSICVOL: set music volume

Sets the volume of a music.

| | |
|---|---|
| **Opcode** | `0x0C0` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 405 times in 196 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Channel** | 0 for the main music, 1 for the second one ([DUALMUSIC](../0bb-dualmusic/)) | `0`, `1` |
| Stack 2 (top) | **Volume** | 0 to 127 | `0` to `127`, mostly `127`, `0`, `20` |

## Description

The volume is saved and used again after a battle or the menu.

## Example

From `bcsaka1a`:

```
PSHN_L 1    # Channel
PSHN_L 127  # Volume
MUSICVOL
```

## See also

[MUSICVOLTRANS](../0c1-musicvoltrans/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICVOL` | 0x51FC70 | Opcode handler |
| `Music_SetVolumeTrans` | 0x46BBC0 | Changes the volume |
