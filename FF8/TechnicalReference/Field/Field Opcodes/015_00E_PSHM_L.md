---
layout: default
parent: Field Opcodes
title: 00E_PSHM_L
nav_order: 15
permalink: /technical-reference/field/field-opcodes/00e-pshm-l/
---

# PSHM\_L: push unsigned 32-bit variable

Reads an unsigned 32-bit savemap variable and pushes it on the stack.

| | |
|---|---|
| **Opcode** | `0x00E` |
| **Category** | Stack and variables |
| **Inline argument** | Variable |
| **Stack** | pops nothing, pushes 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 332 times in 92 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Variable** | Variable number, which is the byte offset in the 1,280-byte variable block of the savemap. See [Variables]({{ site.baseurl }}/technical-reference/miscellaneous/variables/) | `20` to `1028`, mostly `80`, `72`, `360` |
| Pushed back | **Value** | 0 to 16,777,215 | |

## Notes

-   The variable is 32-bit but the value pushed is limited to 24 bits. A negative variable is pushed as 0: use [PSHSM_L](../012-pshsm-l/) for those.
-   Variables 1024 to 1279 are temporary: they are cleared every time a field loads.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PSHM_L` | 0x51CB70 | Opcode handler |
