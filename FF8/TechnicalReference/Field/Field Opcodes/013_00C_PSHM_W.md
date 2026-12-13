---
layout: default
parent: Field Opcodes
title: 00C_PSHM_W
nav_order: 13
permalink: /technical-reference/field/field-opcodes/00c-pshm-w/
---

# PSHM\_W: push unsigned 16-bit variable

Reads an unsigned 16-bit savemap variable and pushes it on the stack.

| | |
|---|---|
| **Opcode** | `0x00C` |
| **Category** | Stack and variables |
| **Inline argument** | Variable |
| **Stack** | pops nothing, pushes 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 7,930 times in 565 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Variable** | Variable number, which is the byte offset in the 1,280-byte variable block of the savemap. See [Variables]({{ site.baseurl }}/technical-reference/miscellaneous/variables/) | `26` to `1046`, mostly `256`, `84`, `528` |
| Pushed back | **Value** | 0 to 65,535 | |

## Notes

-   Variables 1024 to 1279 are temporary: they are cleared every time a field loads.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PSHM_W` | 0x51CB30 | Opcode handler |
