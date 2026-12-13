---
layout: default
parent: Field Opcodes
title: 0CE_BGANIMEFLAG
nav_order: 207
permalink: /technical-reference/field/field-opcodes/0ce-bganimeflag/
---

# BGANIMEFLAG: set the background flags

Stores a value in the background entity. No code that reads it was found.

| | |
|---|---|
| **Opcode** | `0x0CE` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Flags** | Unknown | – |

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGANIMEFLAG` | 0x520880 | Opcode handler |
