---
layout: default
parent: Field Opcodes
title: 05C_MAPJUMP0
nav_order: 93
permalink: /technical-reference/field/field-opcodes/05c-mapjump0/
---

# MAPJUMP0: jump to a field, on a triangle

Leaves the field and loads another one, placing the player at the centre of a triangle.

| | |
|---|---|
| **Opcode** | `0x05C` |
| **Category** | Map jumps |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Never continues: the script stays here until the field unloads |
| **Used by the game** | 1,037 times in 238 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Field** | Destination field ID, a 0-based line of `maplist` | `65` to `979` |
| Stack 2 (top) | **Triangle** | Walkmesh triangle to arrive on | `0` to `343`, mostly `0`, `37`, `128` |

## Description

The player faces direction 0. It is mostly used to start a cutscene, where the first scripts of the new field place the characters anyway: that is why the triangle is nearly always 0.

## Example

From `test5`:

```
PSHN_L 145  # Field
PSHN_L 37   # Triangle
MAPJUMP0
```

## Notes

-   Nothing placed after this opcode runs.
-   It always loads a field. Field IDs below 72 are world map entries and do not lead to the world map here: use [WORLDMAPJUMP](../10d-worldmapjump/). See [Field IDs below 102]({{ site.baseurl }}/technical-reference/field/field-jump/#field-ids-below-102).
-   The last character of the name is the digit 0, not the letter O.

## See also

[MAPJUMP](../029-mapjump/), [MAPJUMP3](../02a-mapjump3/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MAPJUMP0` | 0x521C30 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 1 asks for another field |
| `Field_Walkmesh_PlaceEntitiesOnLoad` | 0x477C90 | Places the player in the new field |
