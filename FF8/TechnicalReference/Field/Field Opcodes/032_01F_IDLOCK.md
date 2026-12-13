---
layout: default
parent: Field Opcodes
title: 01F_IDLOCK
nav_order: 32
permalink: /technical-reference/field/field-opcodes/01f-idlock/
---

# IDLOCK: lock a triangle

Closes a walkmesh triangle: nothing can walk onto it.

| | |
|---|---|
| **Opcode** | `0x01F` |
| **Category** | Walkmesh |
| **Inline argument** | Triangle |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,864 times in 277 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle ID, 0 to 511 | `0` to `487` |

## Description

Used for closed doors and for parts of a room that open later in the story. The lock lasts until [IDUNLOCK](../020-idunlock/) or until the player leaves the field.

## Example

From `bccent_1`:

```
IDLOCK 38  # Triangle
```

## Notes

-   The ID is not checked. Above 511 the opcode writes outside its table.

## See also

[IDUNLOCK](../020-idunlock/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_IDLOCK` | 0x51D7F0 | Opcode handler |
| `FIELD_WALKMESH_BLOCKED_BITS` | 0x1CE4918 | One bit for each triangle |
