---
layout: default
parent: Field Opcodes
title: 140_MUSICSTATUS
nav_order: 321
permalink: /technical-reference/field/field-opcodes/140-musicstatus/
---

# MUSICSTATUS: is music playing

Tests whether a music is playing.

| | |
|---|---|
| **Opcode** | `0x140` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Result** | register 0: 0 if no music is playing, another value if one is |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 7 times in 5 fields |

## Example

From `bgmd4_1`:

```
MUSICSTATUS
```

## See also

[MUSICVOLSYNC](../149-musicvolsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MUSICSTATUS` | 0x51FC20 | Opcode handler |
| `SdMusicPlayStatus` | 0x46B970 | Reads the state of the music |
