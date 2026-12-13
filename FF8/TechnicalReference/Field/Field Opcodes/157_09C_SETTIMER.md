---
layout: default
parent: Field Opcodes
title: 09C_SETTIMER
nav_order: 157
permalink: /technical-reference/field/field-opcodes/09c-settimer/
---

# SETTIMER: set the countdown

Sets the time left on the countdown timer.

| | |
|---|---|
| **Opcode** | `0x09C` |
| **Category** | Countdown timer |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 60 times in 16 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Seconds** | Time left | `0` to `5940`, mostly `5940`, `600`, `1200` (8% computed) |

## Description

The timer is not shown yet: use [DISPTIMER](../09d-disptimer/).

## Example

From `test2`:

```
PSHN_L 5940  # Seconds
SETTIMER
```

## See also

[DISPTIMER](../09d-disptimer/), [GETTIMER](../0a4-gettimer/), [KILLTIMER](../0b9-killtimer/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETTIMER` | 0x5216E0 | Opcode handler |
| `SG_COUNTDOWN` | 0x1CFE92C | Time left |
