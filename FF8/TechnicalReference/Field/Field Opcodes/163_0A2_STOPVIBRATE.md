---
layout: default
parent: Field Opcodes
title: 0A2_STOPVIBRATE
nav_order: 163
permalink: /technical-reference/field/field-opcodes/0a2-stopvibrate/
---

# STOPVIBRATE: stop vibrating

Does nothing on PC.

| | |
|---|---|
| **Opcode** | `0x0A2` |
| **Category** | Screen effects |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## See also

[SETVIBRATE](../0a1-setvibrate/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_STOPVIBRATE` | 0x51F670 | Opcode handler |
