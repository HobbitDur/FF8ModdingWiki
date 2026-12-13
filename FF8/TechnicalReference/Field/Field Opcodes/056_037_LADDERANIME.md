---
layout: default
parent: Field Opcodes
title: 037_LADDERANIME
nav_order: 56
permalink: /technical-reference/field/field-opcodes/037-ladderanime/
---

# LADDERANIME: set ladder animations

Sets the three animations used by [LADDERUP2](../027-ladderup2/) and [LADDERDOWN2](../028-ladderdown2/).

| | |
|---|---|
| **Opcode** | `0x037` |
| **Category** | Animation |
| **Inline argument** | Bottom |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 288 times in 44 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Bottom** | Animation for getting on or off at the bottom | `0`, `3`, `4`, `5`, `6`, `11` |
| Stack 1 (first pushed) | **Top** | Animation for getting on or off at the top | `-2619` to `8`, mostly `4`, `5`, `0` |
| Stack 2 (top) | **Climb** | Animation played while climbing | `0`, `3`, `4`, `5`, `12`, `8341` |

## Description

Going down plays the same animations backwards.

## Example

From `bgmd2_1`:

```
PSHN_L 4       # Top
PSHN_L 4       # Climb
LADDERANIME 3  # Bottom
```

## See also

[LADDERUP2](../027-ladderup2/), [LADDERDOWN2](../028-ladderdown2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LADDERANIME` | 0x51DA00 | Opcode handler |
