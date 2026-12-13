---
layout: default
parent: Field Opcodes
title: 0FC_GETDRESS
nav_order: 253
permalink: /technical-reference/field/field-opcodes/0fc-getdress/
---

# GETDRESS: get the clothes

Reads which clothes a character wears.

| | |
|---|---|
| **Opcode** | `0x0FC` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: 0 normal, 1 alternative |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | – |

## See also

[SETDRESS](../0fb-setdress/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_GETDRESS` | 0x51D960 | Opcode handler |
