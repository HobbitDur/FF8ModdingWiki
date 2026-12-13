---
layout: default
parent: Field Opcodes
title: 164_SPUSYNC
nav_order: 357
permalink: /technical-reference/field/field-opcodes/164-spusync/
---

# SPUSYNC: wait for a moment of the sound stream

Waits until a number of frames has passed since [SPUREADY](../056-spuready/).

| | |
|---|---|
| **Opcode** | `0x164` |
| **Category** | Movies |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Waits until that frame |
| **Used by the game** | 89 times in 2 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Frame** | Frame to wait for, counted from [SPUREADY](../056-spuready/). 0 or -1 waits until the end of the sound | `-1` to `9467` |

## Description

Scripts use a series of them to follow the music exactly, instead of adding up [WAIT](../03c-wait/).

## Example

From `rgcock3`:

```
PSHN_L 1  # Frame (made negative below)
CAL NEG
SPUSYNC
```

## See also

[SPUREADY](../056-spuready/), [WAIT](../03c-wait/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SPUSYNC` | 0x51F5B0 | Opcode handler |
