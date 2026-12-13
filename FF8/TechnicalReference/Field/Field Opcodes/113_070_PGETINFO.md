---
layout: default
parent: Field Opcodes
title: 070_PGETINFO
nav_order: 113
permalink: /technical-reference/field/field-opcodes/070-pgetinfo/
---

# PGETINFO: get the position of a party member

Reads the position, direction and speed of a party member.

| | |
|---|---|
| **Opcode** | `0x070` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | registers, see below |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 232 times in 73 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Party slot** | 0, 1 or 2 | `0`, `1`, `2`, `8` |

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
PSHN_L 1  # Party slot
PGETINFO
```

## See also

[GETINFO](../066-getinfo/), [PCOPYINFO](../115-pcopyinfo/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PGETINFO` | 0x51EEB0 | Opcode handler |
