---
layout: default
parent: Field Opcodes
title: 14C_KEYSCAN2
nav_order: 333
permalink: /technical-reference/field/field-opcodes/14c-keyscan2/
---

# KEYSCAN2: is a physical button held

Tests whether a button is held down, whatever the player's button settings.

| | |
|---|---|
| **Opcode** | `0x14C` |
| **Category** | Player control |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: 1 or 0 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 118 times in 13 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Buttons** | Sum of the buttons to test | `4` to `65535`, mostly `16`, `128`, `64` |

## Description

It reads the buttons **before** the player's button settings are applied, whereas [KEYSCAN](../06d-keyscan/) reads them after. Use it when the text names a physical button.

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

From `gnroad1`:

```
PSHN_L 16  # Buttons
KEYSCAN2
```

## See also

[KEYSCAN](../06d-keyscan/), [KEYON2](../14d-keyon2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_KEYSCAN2` | 0x51DAF0 | Opcode handler |
| `FIELD_PAD_HELD_RAW` | 0x1CE48A0 | Buttons held, before the settings |
