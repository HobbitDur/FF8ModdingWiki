---
layout: default
parent: Field Opcodes
title: 153_ADDSEEDLEVEL
nav_order: 340
permalink: /technical-reference/field/field-opcodes/153-addseedlevel/
---

# ADDSEEDLEVEL: add SeeD points

Adds points to the SeeD rank, or removes some.

| | |
|---|---|
| **Opcode** | `0x153` |
| **Category** | SeeD rank |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 24 times in 14 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Points** | 100 points are one rank. Negative to remove | `-100`, `40`, `60`, `100`, `150` (21% computed) |

## Description

The total stays between 100 (rank 1) and 3,100 (rank A).

## Example

From `bg2f_22`:

```
PSHN_L 100    # Points (made negative below)
CAL NEG
ADDSEEDLEVEL
```

## See also

[SALARYON](../103-salaryon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ADDSEEDLEVEL` | 0x522480 | Opcode handler |
