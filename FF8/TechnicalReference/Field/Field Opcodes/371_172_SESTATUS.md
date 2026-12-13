---
layout: default
parent: Field Opcodes
title: 172_SESTATUS
nav_order: 371
permalink: /technical-reference/field/field-opcodes/172-sestatus/
---

# SESTATUS: is a sound playing

Was meant to test whether a sound effect is playing. On PC the result is always 0.

| | |
|---|---|
| **Opcode** | `0x172` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: always 0 on PC |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 10 times in 3 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Channel** | Sound channel, ignored on PC | `1`, `4`, `8`, `16` |

## Description

Used in the Missile Base, where the player pushes the launcher. Its original name is not in the executable: SESTATUS follows the names of the other opcodes. Older documentation and tools call it UNKNOWN13.

## Example

From `gmshoot1`:

```
PSHN_L 1   # Channel
SESTATUS
```

## See also

[SESTOP](../0cd-sestop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SESTATUS` | 0x520200 | Opcode handler |
| `SdEffectAttrCheck` | 0x46BFC0 | Empty function on PC |
