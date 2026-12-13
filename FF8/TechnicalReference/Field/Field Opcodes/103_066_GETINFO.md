---
layout: default
parent: Field Opcodes
title: 066_GETINFO
nav_order: 103
permalink: /technical-reference/field/field-opcodes/066-getinfo/
---

# GETINFO: get position

Reads the position, direction and speed of this entity.

| | |
|---|---|
| **Opcode** | `0x066` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Result** | registers, see below |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 578 times in 114 fields |

## Description

| Register | Content |
|---|---|
| 0 | X |
| 1 | Y |
| 2 | Z |
| 3 | not written |
| 4 | Facing, 0 to 255 |
| 5 | Walkmesh triangle |
| 6 | Movement speed |

Read them with [PSHI_L](../008-pshi-l/).

## Example

From `bccent_1`:

```
GETINFO
```

## See also

[PGETINFO](../070-pgetinfo/), [COPYINFO](../114-copyinfo/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_GETINFO` | 0x51EE30 | Opcode handler |
