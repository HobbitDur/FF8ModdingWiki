---
layout: default
parent: Field Opcodes
title: 125_ADDITEM
nav_order: 294
permalink: /technical-reference/field/field-opcodes/125-additem/
---

# ADDITEM: give an item

Gives items to the player.

| | |
|---|---|
| **Opcode** | `0x125` |
| **Category** | Items, money and cards |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 172 times in 75 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Quantity** | Number of items | `-1`, `1`, `5`, `10`, `20`, `99`, `100`, `255` |
| Stack 2 (top) | **Item** | [Item ID]({{ site.baseurl }}/technical-reference/list/item/) | `1` to `198` |

## Description

No message is shown: scripts use [AMESW](../064-amesw/) for that.

## Example

From `bgeat1a`:

```
PSHN_L 1   # Quantity
PSHN_L 30  # Item
ADDITEM
```

## Notes

-   The quantity comes before the item.

## See also

[HASITEM](../16a-hasitem/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ADDITEM` | 0x522380 | Opcode handler |
| `AddItemToInventory` | 0x47ED00 | Adds the items |
