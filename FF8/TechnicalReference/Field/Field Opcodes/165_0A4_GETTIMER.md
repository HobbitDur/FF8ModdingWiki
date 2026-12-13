---
layout: default
parent: Field Opcodes
title: 0A4_GETTIMER
nav_order: 165
permalink: /technical-reference/field/field-opcodes/0a4-gettimer/
---

# GETTIMER: get the countdown

Reads the time left on the countdown timer.

| | |
|---|---|
| **Opcode** | `0x0A4` |
| **Category** | Countdown timer |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Result** | register 0: seconds left |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 157 times in 100 fields |

## Example

From `bccent1a`:

```
GETTIMER
```

## See also

[SETTIMER](../09c-settimer/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_GETTIMER` | 0x521710 | Opcode handler |
| `SG_COUNTDOWN` | 0x1CFE92C | Time left |
