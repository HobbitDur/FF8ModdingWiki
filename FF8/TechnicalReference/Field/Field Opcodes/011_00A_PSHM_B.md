---
layout: default
parent: Field Opcodes
title: 00A_PSHM_B
nav_order: 11
permalink: /technical-reference/field/field-opcodes/00a-pshm-b/
---

# PSHM\_B: push unsigned 8-bit variable

Reads an unsigned 8-bit savemap variable and pushes it on the stack.

| | |
|---|---|
| **Opcode** | `0x00A` |
| **Category** | Stack and variables |
| **Inline argument** | Variable |
| **Stack** | pops nothing, pushes 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 86,044 times in 692 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Variable** | Variable number, which is the byte offset in the 1,280-byte variable block of the savemap. See [Variables]({{ site.baseurl }}/technical-reference/miscellaneous/variables/) | `258` to `1074` |
| Pushed back | **Value** | 0 to 255 | |

## Notes

-   Variables 1024 to 1279 are temporary: they are cleared every time a field loads.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PSHM_B` | 0x51CAF0 | Opcode handler |
