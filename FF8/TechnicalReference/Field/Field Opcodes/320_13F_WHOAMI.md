---
layout: default
parent: Field Opcodes
title: 13F_WHOAMI
nav_order: 320
permalink: /technical-reference/field/field-opcodes/13f-whoami/
---

# WHOAMI: who plays this character

During a Laguna dream, tells which party member is behind a character.

| | |
|---|---|
| **Opcode** | `0x13F` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: character ID of the party member, or 255 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2 times in 1 field |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `9`, `10` |

## Description

For example, for Kiros it gives the character whose junctions Kiros is using. Outside a dream, it gives the same ID.

## Example

From `ewbrdg1`:

```
PSHN_L 9  # Character
WHOAMI
```

## See also

[JUNCTION](../109-junction/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_WHOAMI` | 0x51EF70 | Opcode handler |
| `Savemap_FindCharaIndex` | 0x52CC20 | Finds the character |
