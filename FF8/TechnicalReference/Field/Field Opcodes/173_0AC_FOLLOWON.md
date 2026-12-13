---
layout: default
parent: Field Opcodes
title: 0AC_FOLLOWON
nav_order: 173
permalink: /technical-reference/field/field-opcodes/0ac-followon/
---

# FOLLOWON: follow

This party member follows the player again.

| | |
|---|---|
| **Opcode** | `0x0AC` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 450 times in 101 fields |

## Description

Nothing happens if the entity is not in the party.

## Example

From `bcform1a`:

```
FOLLOWON
```

## See also

[FOLLOWOFF](../0ab-followoff/), [JOIN](../093-join/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FOLLOWON` | 0x51ECF0 | Opcode handler |
