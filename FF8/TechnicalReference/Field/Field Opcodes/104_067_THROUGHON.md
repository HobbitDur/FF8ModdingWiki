---
layout: default
parent: Field Opcodes
title: 067_THROUGHON
nav_order: 104
permalink: /technical-reference/field/field-opcodes/067-throughon/
---

# THROUGHON: walk-through on

Lets the player and other entities walk through this one.

| | |
|---|---|
| **Opcode** | `0x067` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 3,362 times in 464 fields |

## Example

From `bccent1a`:

```
THROUGHON
```

## See also

[THROUGHOFF](../068-throughoff/), [PUSHRADIUS](../063-pushradius/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_THROUGHON` | 0x51ED40 | Opcode handler |
