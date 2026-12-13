---
layout: default
parent: Field Opcodes
title: 068_THROUGHOFF
nav_order: 105
permalink: /technical-reference/field/field-opcodes/068-throughoff/
---

# THROUGHOFF: walk-through off

Makes this entity block the way again.

| | |
|---|---|
| **Opcode** | `0x068` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,074 times in 266 fields |

## Description

Entities block the way by default.

## Example

From `bccent1a`:

```
THROUGHOFF
```

## See also

[THROUGHON](../067-throughon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_THROUGHOFF` | 0x51ED60 | Opcode handler |
