---
layout: default
parent: Field Opcodes
title: 0FB_SETDRESS
nav_order: 252
permalink: /technical-reference/field/field-opcodes/0fb-setdress/
---

# SETDRESS: set the clothes

Chooses the clothes a character wears in battle and in the menu.

| | |
|---|---|
| **Opcode** | `0x0FB` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 190 times in 47 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | `0`, `1`, `5`, `8`, `9`, `10` |
| Stack 2 (top) | **Clothes** | 0 for the normal clothes, 1 for the alternative ones, such as the SeeD uniform | `0`, `1` |

## Example

From `bdenter1`:

```
PSHN_L 1  # Character
PSHN_L 1  # Clothes
SETDRESS
```

## Notes

-   The model shown in the field is chosen by [SETMODEL](../02b-setmodel/).

## See also

[GETDRESS](../0fc-getdress/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETDRESS` | 0x51D910 | Opcode handler |
