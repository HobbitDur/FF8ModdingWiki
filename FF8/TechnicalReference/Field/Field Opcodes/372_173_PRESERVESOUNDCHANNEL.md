---
layout: default
parent: Field Opcodes
title: 173_PRESERVESOUNDCHANNEL
nav_order: 372
permalink: /technical-reference/field/field-opcodes/173-preservesoundchannel/
---

# PRESERVESOUNDCHANNEL: keep a sound during a map jump

Keeps a sound effect playing when the next field loads.

| | |
|---|---|
| **Opcode** | `0x173` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 3 times in 3 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Channel** | Channel mask, one bit for each channel. [SESTOP](../0cd-sestop/) and the volume opcodes use the same value | `1`, `512` |

## Description

Normally all the sound effects stop when the field changes.

## Example

From `ebinhi1`:

```
PSHN_L 1              # Channel
PRESERVESOUNDCHANNEL
```

## See also

[EFFECTPLAY2](../021-effectplay2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PRESERVESOUNDCHANNEL` | 0x520230 | Opcode handler |
| `FIELD_SFX_STOP_MASK_ON_EXIT` | 0x1CE4914 | Channels to stop |
