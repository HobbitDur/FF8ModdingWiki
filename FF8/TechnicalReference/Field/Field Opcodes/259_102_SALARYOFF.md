---
layout: default
parent: Field Opcodes
title: 102_SALARYOFF
nav_order: 259
permalink: /technical-reference/field/field-opcodes/102-salaryoff/
---

# SALARYOFF: pay off

Stops the SeeD pay, and its messages.

| | |
|---|---|
| **Opcode** | `0x102` |
| **Category** | SeeD rank |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 27 times in 25 fields |

## Description

SeeDs are paid after a number of steps, depending on their rank. The pay also stops during the Laguna dreams.

## Example

From `doan1_1`:

```
SALARYOFF
```

## See also

[SALARYON](../103-salaryon/), [SALARYDISPOFF](../104-salarydispoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SALARYOFF` | 0x51DB90 | Opcode handler |
| `Field_PaySeedSalary` | 0x52B140 | Pays the SeeD |
