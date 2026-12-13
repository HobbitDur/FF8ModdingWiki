---
layout: default
parent: Field Opcodes
title: 01B_DEBUG
nav_order: 28
permalink: /technical-reference/field/field-opcodes/01b-debug/
---

# DEBUG: debug

Development leftover. It sets a flag that nothing reads.

| | |
|---|---|
| **Opcode** | `0x01B` |
| **Category** | Script control |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | never |

## Description

No game script uses it.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_DEBUG` | 0x51D700 | Opcode handler |
