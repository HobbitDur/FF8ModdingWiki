---
layout: default
parent: Field Opcodes
title: 05A_PUSHOFF
nav_order: 91
permalink: /technical-reference/field/field-opcodes/05a-pushoff/
---

# PUSHOFF: push off

Walking into this entity no longer starts its push script.

| | |
|---|---|
| **Opcode** | `0x05A` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 220 times in 74 fields |

## Description

The entity still blocks the way: use [THROUGHON](../067-throughon/) for that.

## Example

From `bcgate1a`:

```
PUSHOFF
```

## See also

[PUSHON](../059-pushon/), [THROUGHON](../067-throughon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PUSHOFF` | 0x51EC10 | Opcode handler |
