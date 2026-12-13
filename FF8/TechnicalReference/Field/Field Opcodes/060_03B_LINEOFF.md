---
layout: default
parent: Field Opcodes
title: 03B_LINEOFF
nav_order: 60
permalink: /technical-reference/field/field-opcodes/03b-lineoff/
---

# LINEOFF: turn the line off

Turns the trigger line of this entity off: the player no longer starts its scripts.

| | |
|---|---|
| **Opcode** | `0x03B` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 900 times in 268 fields |

## Example

From `bcform_1`:

```
LINEOFF
```

## See also

[SETLINE](../039-setline/), [LINEON](../03a-lineon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LINEOFF` | 0x51DD00 | Opcode handler |
