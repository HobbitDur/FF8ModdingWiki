---
layout: default
parent: Field Opcodes
title: 0C2_MUSICVOLFADE
nav_order: 195
permalink: /technical-reference/field/field-opcodes/0c2-musicvolfade/
---

# MUSICVOLFADE: fade the music volume from a level

Sets the volume of a music, then changes it little by little.

| | |
|---|---|
| **Opcode** | `0x0C2` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 4 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 11 times in 7 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Channel** | 0 for the main music, 1 for the second one ([DUALMUSIC](../0bb-dualmusic/)) | always `0` |
| Stack 2 | **Duration** | Number of frames | `60`, `90`, `120`, `200`, `240` |
| Stack 3 | **Start volume** | 0 to 127 | `0`, `10`, `55`, `127`, `180` |
| Stack 4 (top) | **End volume** | 0 to 127 | `0`, `30`, `100`, `127` |

## Description

The script does not wait.

## Example

From `bvtr_3`:

```
PSHN_L 0      # Channel
PSHN_L 240    # Duration
PSHN_L 10     # Start volume
PSHN_L 100    # End volume
MUSICVOLFADE
```

## Notes

-   On PC the duration is doubled and cut to 8 bits: 128 frames or more wrap around to a shorter fade, and less than 25 frames is immediate.

## See also

[MUSICVOLTRANS](../0c1-musicvoltrans/), [MUSICVOLSYNC](../149-musicvolsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICVOLFADE` | 0x51FD40 | Opcode handler |
| `Music_SetVolumeFromTo` | 0x46BC50 | Changes the volume |
