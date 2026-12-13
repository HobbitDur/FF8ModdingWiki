---
layout: default
parent: Field Opcodes
title: 161_ADDMAGIC
nav_order: 354
permalink: /technical-reference/field/field-opcodes/161-addmagic/
---

# ADDMAGIC: give magic

Gives spells to a party member.

| | |
|---|---|
| **Opcode** | `0x161` |
| **Category** | Draw points and magic |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 55 times in 4 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `0`, `1`, `2`, `3`, `4`, `5`, `7` (56% computed) |
| Stack 2 | **Magic** | [Magic ID]({{ site.baseurl }}/technical-reference/list/magic-list/) | `2` to `50` (27% computed) |
| Stack 3 (top) | **Quantity** | Number of spells. It stops at 100 in stock | `1`, `3`, `100` |

## Description

Nothing happens if the character is not in the party.

## Example

From `bgbook_2`:

```
PSHN_L 1   # Character
PSHN_L 16  # Magic
PSHN_L 1   # Quantity
ADDMAGIC
```

## See also

[DRAWPOINT](../137-drawpoint/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ADDMAGIC` | 0x5222D0 | Opcode handler |
| `Save_AddOneMagic` | 0x47EE00 | Adds one spell |
