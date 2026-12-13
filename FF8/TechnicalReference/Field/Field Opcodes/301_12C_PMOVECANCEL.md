---
layout: default
parent: Field Opcodes
title: 12C_PMOVECANCEL
nav_order: 301
permalink: /technical-reference/field/field-opcodes/12c-pmovecancel/
---

# PMOVECANCEL: stop the movement of a party member

Stops the movement of a party member.

| | |
|---|---|
| **Opcode** | `0x12C` |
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

[MOVECANCEL](../12b-movecancel/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PMOVECANCEL` | 0x5246F0 | Opcode handler |
