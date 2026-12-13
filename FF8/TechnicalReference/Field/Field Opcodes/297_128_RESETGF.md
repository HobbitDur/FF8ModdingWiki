---
layout: default
parent: Field Opcodes
title: 128_RESETGF
nav_order: 297
permalink: /technical-reference/field/field-opcodes/128-resetgf/
---

# RESETGF: remove the junctions

Takes off all the GF, magic and abilities a character has junctioned.

| | |
|---|---|
| **Opcode** | `0x128` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 36 times in 8 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `1`, `2`, `3`, `4`, `5`, `6`, `7` |

## Description

Used before a character leaves the group, so that their GF stay available.

## Example

From `bghoke_2`:

```
PSHN_L 1  # Character
RESETGF
```

## See also

[SUBMEMBER](../08d-submember/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RESETGF` | 0x51EA10 | Opcode handler |
| `Character_RemoveAllJunctions` | 0x4ACE50 | Removes the junctions of a character |
