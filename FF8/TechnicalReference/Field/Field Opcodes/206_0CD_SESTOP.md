---
layout: default
parent: Field Opcodes
title: 0CD_SESTOP
nav_order: 206
permalink: /technical-reference/field/field-opcodes/0cd-sestop/
---

# SESTOP: stop a sound

Stops a sound effect.

| | |
|---|---|
| **Opcode** | `0x0CD` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 449 times in 167 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Channel** | Channel mask, one bit for each channel. [SESTOP](../0cd-sestop/) and the volume opcodes use the same value | `1` to `1023`, mostly `2`, `1`, `4` |

## Example

From `bdifrit1`:

```
PSHN_L 2  # Channel
SESTOP
```

## See also

[EFFECTPLAY2](../021-effectplay2/), [SEVOLTRANS](../0c8-sevoltrans/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SESTOP` | 0x5201A0 | Opcode handler |
| `Sfx_Stop_Mask` | 0x46B450 | Stops the sound |
