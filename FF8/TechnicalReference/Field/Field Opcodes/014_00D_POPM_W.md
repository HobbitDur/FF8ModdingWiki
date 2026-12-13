---
layout: default
parent: Field Opcodes
title: 00D_POPM_W
nav_order: 14
permalink: /technical-reference/field/field-opcodes/00d-popm-w/
---

# POPM\_W: pop to 16-bit variable

Stores the top of the stack in a 16-bit savemap variable.

| | |
|---|---|
| **Opcode** | `0x00D` |
| **Category** | Stack and variables |
| **Inline argument** | Variable |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,662 times in 362 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Variable** | Variable number, which is the byte offset in the 1,280-byte variable block of the savemap. See [Variables]({{ site.baseurl }}/technical-reference/miscellaneous/variables/) | `16` to `1046`, mostly `256`, `528`, `1024` |
| Stack | **Value** | Only the low 16 bits are kept | `0` to `5999` (15% computed) |

## Notes

-   Variables 1024 to 1279 are temporary: they are cleared every time a field loads.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_POPM_W` | 0x51CCD0 | Opcode handler |
