---
layout: default
parent: Field Opcodes
title: 0CE_BGANIMEFLAG
nav_order: 207
permalink: /technical-reference/field/field-opcodes/0ce-bganimeflag/
---

# BGANIMEFLAG: set the background flags

Does nothing on PC.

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
| Stack | **Flags** | Stored in the background entity, never read | – |

## Description

Only five functions of the PC version use background entities, and none of them reads this value.

## See also

[BGANIMESPEED](../09b-bganimespeed/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGANIMEFLAG` | 0x520880 | Opcode handler |
