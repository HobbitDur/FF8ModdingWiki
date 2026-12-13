---
layout: default
parent: Field Opcodes
title: 119_AXISSYNC
nav_order: 282
permalink: /technical-reference/field/field-opcodes/119-axissync/
---

# AXISSYNC: wait for the controls

Waits until [AXIS](../118-axis/) has finished.

| | |
|---|---|
| **Opcode** | `0x119` |
| **Category** | Player control |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the change ends |
| **Used by the game** | never |

## See also

[AXIS](../118-axis/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_AXISSYNC` | 0x5261A0 | Opcode handler |
