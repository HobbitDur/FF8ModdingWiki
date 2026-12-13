---
layout: default
parent: Field Opcodes
title: 06D_KEYSCAN
nav_order: 110
permalink: /technical-reference/field/field-opcodes/06d-keyscan/
---

# KEYSCAN: is a button held

Tests whether a button is held down.

| | |
|---|---|
| **Opcode** | `0x06D` |
| **Category** | Player control |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: 1 or 0 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 459 times in 125 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Buttons** | Sum of the buttons to test | `4` to `65535`, mostly `192`, `128`, `16` |

## Description

| Value | PlayStation button | Use |
|---|---|---|
| 1 | L2 | |
| 2 | R2 | |
| 4 | L1 | |
| 8 | R1 | |
| 16 | Triangle | Cancel, walk |
| 32 | Circle | Menu |
| 64 | Cross | Confirm, talk |
| 128 | Square | Card game |
| 2048 | Start | Pause |
| 4096 | Up | |
| 8192 | Right | |
| 16384 | Down | |
| 32768 | Left | |

Add the values to test several buttons: the result is 1 if any of them matches. For example 192 is confirm or card game.

## Example

From `bg2f_31`:

```
PSHN_L 192  # Buttons
KEYSCAN
```

## See also

[KEYON](../06e-keyon/), [KEYSCAN2](../14c-keyscan2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_KEYSCAN` | 0x51DA50 | Opcode handler |
| `FIELD_PAD_HELD_MASK` | 0x1CE48B0 | Buttons held this frame |
