---
layout: default
parent: Field Opcodes
title: 0BF_MUSICSTOP
nav_order: 192
permalink: /technical-reference/field/field-opcodes/0bf-musicstop/
---

# MUSICSTOP: stop the music

Stops a music.

| | |
|---|---|
| **Opcode** | `0x0BF` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 225 times in 134 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Channel** | 0 for the main music, 1 for the second one ([DUALMUSIC](../0bb-dualmusic/)) | `0`, `1` |

## Example

From `bcform_1`:

```
PSHN_L 1   # Channel
MUSICSTOP
```

## See also

[MUSICVOLTRANS](../0c1-musicvoltrans/), [DUALMUSIC](../0bb-dualmusic/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICSTOP` | 0x51FBD0 | Opcode handler |
| `Music_StopChannelOrAll` | 0x46B800 | Stops a music |
