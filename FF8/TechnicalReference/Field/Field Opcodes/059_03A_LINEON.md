---
layout: default
parent: Field Opcodes
title: 03A_LINEON
nav_order: 59
permalink: /technical-reference/field/field-opcodes/03a-lineon/
---

# LINEON: turn the line on

Turns the trigger line of this entity on.

| | |
|---|---|
| **Opcode** | `0x03A` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 160 times in 64 fields |

## Description

[SETLINE](../039-setline/) already turns it on. This undoes [LINEOFF](../03b-lineoff/).

## Example

From `bghall1a`:

```
LINEON
```

## See also

[SETLINE](../039-setline/), [LINEOFF](../03b-lineoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LINEON` | 0x51DCE0 | Opcode handler |
