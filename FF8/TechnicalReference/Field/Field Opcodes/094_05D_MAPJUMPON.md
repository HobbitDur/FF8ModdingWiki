---
layout: default
parent: Field Opcodes
title: 05D_MAPJUMPON
nav_order: 94
permalink: /technical-reference/field/field-opcodes/05d-mapjumpon/
---

# MAPJUMPON: enable exits

Lets the player leave the field through its exits again.

| | |
|---|---|
| **Opcode** | `0x05D` |
| **Category** | Map jumps |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 16 times in 15 fields |

## Description

Exits are enabled by default. This only undoes [MAPJUMPOFF](../05e-mapjumpoff/).

## Example

From `bg2f_21`:

```
MAPJUMPON
```

## See also

[MAPJUMPOFF](../05e-mapjumpoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MAPJUMPON` | 0x521CB0 | Opcode handler |
| `FIELD_EXITS_DISABLED` | 0x1CE4902 | 1 when the exits are disabled |
