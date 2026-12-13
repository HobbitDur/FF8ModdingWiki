---
layout: default
parent: Field Opcodes
title: 105_SALARYDISPON
nav_order: 262
permalink: /technical-reference/field/field-opcodes/105-salarydispon/
---

# SALARYDISPON: pay message on

Shows the message when the SeeD pay arrives.

| | |
|---|---|
| **Opcode** | `0x105` |
| **Category** | SeeD rank |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 4 times in 1 field |

## Example

From `gmmoni1`:

```
SALARYDISPON
```

## See also

[SALARYDISPOFF](../104-salarydispoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SALARYDISPON` | 0x51DC10 | Opcode handler |
