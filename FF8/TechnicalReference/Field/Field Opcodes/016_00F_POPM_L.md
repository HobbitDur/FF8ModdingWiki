---
layout: default
parent: Field Opcodes
title: 00F_POPM_L
nav_order: 16
permalink: /technical-reference/field/field-opcodes/00f-popm-l/
---

# POPM\_L: pop to 32-bit variable

Stores the top of the stack in a 32-bit savemap variable.

| | |
|---|---|
| **Opcode** | `0x00F` |
| **Category** | Stack and variables |
| **Inline argument** | Variable |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 188 times in 17 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Variable** | Variable number, which is the byte offset in the 1,280-byte variable block of the savemap. See [Variables]({{ site.baseurl }}/technical-reference/miscellaneous/variables/) | `80` to `1056`, mostly `1040`, `1044`, `360` |
| Stack | **Value** | All 32 bits are stored | `-8100` to `8100` (73% computed) |

## Notes

-   Variables 1024 to 1279 are temporary: they are cleared every time a field loads.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_POPM_L` | 0x51CD00 | Opcode handler |
