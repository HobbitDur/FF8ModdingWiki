---
layout: default
parent: Field Opcodes
title: 020_IDUNLOCK
nav_order: 33
permalink: /technical-reference/field/field-opcodes/020-idunlock/
---

# IDUNLOCK: unlock a triangle

Opens a walkmesh triangle closed by [IDLOCK](../01f-idlock/).

| | |
|---|---|
| **Opcode** | `0x020` |
| **Category** | Walkmesh |
| **Inline argument** | Triangle |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 481 times in 88 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Triangle** | Walkmesh triangle ID, 0 to 511 | `0` to `487` |

## Example

From `bcform1a`:

```
IDUNLOCK 20  # Triangle
```

## See also

[IDLOCK](../01f-idlock/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_IDUNLOCK` | 0x51D830 | Opcode handler |
| `FIELD_WALKMESH_BLOCKED_BITS` | 0x1CE4918 | One bit for each triangle |
