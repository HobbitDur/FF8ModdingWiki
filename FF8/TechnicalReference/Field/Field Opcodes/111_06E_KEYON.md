---
layout: default
parent: Field Opcodes
title: 06E_KEYON
nav_order: 111
permalink: /technical-reference/field/field-opcodes/06e-keyon/
---

# KEYON: is a button pressed

Tests whether a button has just been pressed.

| | |
|---|---|
| **Opcode** | `0x06E` |
| **Category** | Player control |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: 1 or 0 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 74 times in 36 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Buttons** | Sum of the buttons to test | `16` to `32768`, mostly `192`, `64`, `128` |

## Description

It is true only on the frame the button goes down.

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

From `bchtl_1`:

```
PSHN_L 192  # Buttons
KEYON
```

## See also

[KEYSCAN](../06d-keyscan/), [KEYON2](../14d-keyon2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_KEYON` | 0x51DAA0 | Opcode handler |
| `FIELD_PAD_PRESSED_MASK` | 0x1CE48B8 | Buttons pressed this frame |
