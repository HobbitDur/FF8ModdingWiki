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
| **Used by the game** | 285 times in 42 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Bottom** | Animation for getting on or off at the bottom | `0`, `3`, `4`, `5`, `6`, `11` |
| Stack 1 (first pushed) | **Top** | Animation for getting on or off at the top | `0`, `3`, `4`, `5`, `6`, `7`, `8` |
| Stack 2 (top) | **Climb** | Animation played while climbing | `3`, `4`, `5`, `12` |

## Description

Going down plays the same animations backwards.

## Example

From `bgmd2_1`:

```
PSHN_L 4       # Top
PSHN_L 4       # Climb
LADDERANIME 3  # Bottom
```

## Notes

-   The demo scripts left in the field archive do not have this opcode: see [older formats](../../field-file-format/field-scripts/#older-formats). Their opcodes after `0x036` have numbers 2 lower.

## See also

[LADDERUP2](../027-ladderup2/), [LADDERDOWN2](../028-ladderdown2/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LADDERANIME` | 0x51DA00 | Opcode handler |
