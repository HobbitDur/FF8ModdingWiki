---
layout: default
parent: Field Opcodes
title: 115_PCOPYINFO
nav_order: 278
permalink: /technical-reference/field/field-opcodes/115-pcopyinfo/
---

# PCOPYINFO: copy the position of a party member

Moves this entity to the place of a party member, with the same direction and speed.

| | |
|---|---|
| **Opcode** | `0x115` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Party slot** | 0, 1 or 2 | – |

## See also

[COPYINFO](../114-copyinfo/), [PGETINFO](../070-pgetinfo/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PCOPYINFO` | 0x51F140 | Opcode handler |
