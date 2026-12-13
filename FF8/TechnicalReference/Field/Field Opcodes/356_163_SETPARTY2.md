---
layout: default
parent: Field Opcodes
title: 163_SETPARTY2
nav_order: 356
permalink: /technical-reference/field/field-opcodes/163-setparty2/
---

# SETPARTY2: prepare the second party

Puts the characters who are not in the party in the second party, used by [SWAP](../162-swap/).

| | |
|---|---|
| **Opcode** | `0x163` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Description

It looks at characters 0 to 5 (Squall, Zell, Irvine, Quistis, Rinoa, Selphie).

## See also

[SWAP](../162-swap/), [LASTIN](../157-lastin/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETPARTY2` | 0x51E860 | Opcode handler |
