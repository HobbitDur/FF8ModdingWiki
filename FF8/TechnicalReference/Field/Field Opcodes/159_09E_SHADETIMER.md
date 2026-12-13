---
layout: default
parent: Field Opcodes
title: 09E_SHADETIMER
nav_order: 159
permalink: /technical-reference/field/field-opcodes/09e-shadetimer/
---

# SHADETIMER: set the countdown colour

Sets the shade of the digits of the countdown timer.

| | |
|---|---|
| **Opcode** | `0x09E` |
| **Category** | Countdown timer |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Shade** | Shade of the digits | – |

## See also

[DISPTIMER](../09d-disptimer/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SHADETIMER` | 0x5217F0 | Opcode handler |
| `Countdown_SetTextShade` | 0x4A6CB0 | Stores the value |
