---
layout: default
parent: Field Opcodes
title: 103_SALARYON
nav_order: 260
permalink: /technical-reference/field/field-opcodes/103-salaryon/
---

# SALARYON: pay on

Starts the SeeD pay, and its messages.

| | |
|---|---|
| **Opcode** | `0x103` |
| **Category** | SeeD rank |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `bgrank1` |

## Description

SeeDs are paid after a number of steps, depending on their rank. The pay also stops during the Laguna dreams.

## Example

From `bgrank1`:

```
SALARYON
```

## See also

[SALARYOFF](../102-salaryoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SALARYON` | 0x51DBC0 | Opcode handler |
| `Field_PaySeedSalary` | 0x52B140 | Pays the SeeD |
