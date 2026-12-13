---
layout: default
parent: Field Opcodes
title: 0FA_INITTRACE
nav_order: 251
permalink: /technical-reference/field/field-opcodes/0fa-inittrace/
---

# INITTRACE: reset the followers' path

Forgets the path the two followers walk on, and starts it again from where the player is.

| | |
|---|---|
| **Opcode** | `0x0FA` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 44 times in 16 fields |

## Description

The followers walk on the last 64 positions of the player. Use it after moving the player with [SET3](../01e-set3/) or a similar opcode, so that the others do not walk back to the old place.

## Example

From `bccent1a`:

```
INITTRACE
```

## See also

[JOIN](../093-join/), [FOLLOWON](../0ac-followon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `Script_INITTRACE` | 0x526190 | Opcode handler |
| `Field_Party_ResetFollowerTrail` | 0x47A900 | Resets the path |
