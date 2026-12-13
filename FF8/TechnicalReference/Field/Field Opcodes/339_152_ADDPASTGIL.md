---
layout: default
parent: Field Opcodes
title: 152_ADDPASTGIL
nav_order: 339
permalink: /technical-reference/field/field-opcodes/152-addpastgil/
---

# ADDPASTGIL: add money to Laguna

Gives gil to Laguna's party, or takes some. Their money is separate.

| | |
|---|---|
| **Opcode** | `0x152` |
| **Category** | Items, money and cards |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2 times in 2 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Gil** | Negative to take money | `-2900`, `-100` |

## Description

Works like [ADDGIL](../151-addgil/). The current amount is in variable 76.

## Example

From `glhtl1`:

```
PSHN_L 100  # Gil (made negative below)
CAL NEG
ADDPASTGIL
```

## See also

[ADDGIL](../151-addgil/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ADDPASTGIL` | 0x522420 | Opcode handler |
