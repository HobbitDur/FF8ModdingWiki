---
layout: default
parent: Field Opcodes
title: 0C1_MUSICVOLTRANS
nav_order: 194
permalink: /technical-reference/field/field-opcodes/0c1-musicvoltrans/
---

# MUSICVOLTRANS: fade the music volume

Changes the volume of a music little by little.

| | |
|---|---|
| **Opcode** | `0x0C1` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 453 times in 204 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Channel** | 0 for the main music, 1 for the second one ([DUALMUSIC](../0bb-dualmusic/)) | `0`, `1` |
| Stack 2 | **Duration** | Number of frames | `0` to `450` |
| Stack 3 (top) | **Volume** | Final volume, 0 to 127 | `0` to `127`, mostly `0`, `127`, `100` |

## Description

The script does not wait.

## Example

From `bcport_2`:

```
PSHN_L 1       # Channel
PSHN_L 60      # Duration
PSHN_L 127     # Volume
MUSICVOLTRANS
```

## Notes

-   On PC the duration is doubled and cut to 8 bits: 128 frames or more wrap around to a shorter fade, and less than 25 frames is immediate.

## See also

[MUSICVOL](../0c0-musicvol/), [MUSICVOLFADE](../0c2-musicvolfade/), [MUSICVOLSYNC](../149-musicvolsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICVOLTRANS` | 0x51FCD0 | Opcode handler |
| `Music_SetVolumeTrans` | 0x46BBC0 | Changes the volume |
