---
layout: default
parent: Field Opcodes
title: 16A_HASITEM
nav_order: 363
permalink: /technical-reference/field/field-opcodes/16a-hasitem/
---

# HASITEM: has an item

Tests whether the player has an item.

| | |
|---|---|
| **Opcode** | `0x16A` |
| **Category** | Items, money and cards |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: 1 or 0 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 4 times in 3 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Item** | [Item ID]({{ site.baseurl }}/technical-reference/list/item/) | `163`, `164` |

## Example

From `ehback2`:

```
PSHN_L 164  # Item
HASITEM
```

## See also

[ADDITEM](../125-additem/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_HAS_ITEM` | 0x522350 | Opcode handler |
| `hasItem` | 0x56DAF0 | Looks in the inventory |
