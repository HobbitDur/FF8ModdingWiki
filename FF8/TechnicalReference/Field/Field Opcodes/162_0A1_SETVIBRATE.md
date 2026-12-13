---
layout: default
parent: Field Opcodes
title: 0A1_SETVIBRATE
nav_order: 162
permalink: /technical-reference/field/field-opcodes/0a1-setvibrate/
---

# SETVIBRATE: vibrate

Makes the controller vibrate.

| | |
|---|---|
| **Opcode** | `0x0A1` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 140 times in 57 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Pattern** | Index in the table of vibration patterns | `0` to `44` |
| Stack 2 (top) | **Priority** | A vibration can only replace one with the same priority or a lower one | `1` to `20`, mostly `1`, `3`, `2` |

## Description

Up to four patterns can be active at the same time.

## Example

From `bgmast_1`:

```
PSHN_L 21   # Pattern
PSHN_L 1    # Priority
SETVIBRATE
```

## See also

[STOPVIBRATE](../0a2-stopvibrate/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETVIBRATE` | 0x51F620 | Opcode handler |
| `BdSound_ClaimVoiceSlot` | 0x4A29A0 | Starts a pattern |
| `FIELD_VIBRATION_PATTERNS` | 0xB8DCB0 | Table of patterns |
