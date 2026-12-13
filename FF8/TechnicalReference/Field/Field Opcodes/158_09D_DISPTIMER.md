---
layout: default
parent: Field Opcodes
title: 09D_DISPTIMER
nav_order: 158
permalink: /technical-reference/field/field-opcodes/09d-disptimer/
---

# DISPTIMER: show the countdown

Shows the countdown timer and starts it.

| | |
|---|---|
| **Opcode** | `0x09D` |
| **Category** | Countdown timer |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 51 times in 32 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X** | Left of the timer on the screen | `10`, `12`, `20`, `220`, `240`, `250` |
| Stack 2 (top) | **Y** | Top of the timer | `10`, `12`, `20`, `25`, `190`, `200` |

## Description

The timer also goes on during battles, which end when it reaches 0.

## Example

From `doani1_2`:

```
PSHN_L 20  # X
PSHN_L 20  # Y
DISPTIMER
```

## See also

[SETTIMER](../09c-settimer/), [KILLTIMER](../0b9-killtimer/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DISPTIMER` | 0x521730 | Opcode handler |
| `Countdown_SetScreenPosition` | 0x4A6CE0 | Places the timer |
