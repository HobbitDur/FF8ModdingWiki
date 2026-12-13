---
layout: default
parent: Field Opcodes
title: 00B_POPM_B
nav_order: 12
permalink: /technical-reference/field/field-opcodes/00b-popm-b/
---

# POPM\_B: pop to 8-bit variable

Stores the top of the stack in an 8-bit savemap variable.

| | |
|---|---|
| **Opcode** | `0x00B` |
| **Category** | Stack and variables |
| **Inline argument** | Variable |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 60,490 times in 640 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Variable** | Variable number, which is the byte offset in the 1,280-byte variable block of the savemap. See [Variables]({{ site.baseurl }}/technical-reference/miscellaneous/variables/) | `86` to `1074` |
| Stack | **Value** | Only the low 8 bits are kept | `-100` to `770`, mostly `1`, `0`, `2` (70% computed) |

## Notes

-   Variables 1024 to 1279 are temporary: they are cleared every time a field loads.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_POPM_B` | 0x51CCA0 | Opcode handler |
