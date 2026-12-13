---
layout: default
parent: Field Opcodes
title: 104_SALARYDISPOFF
nav_order: 261
permalink: /technical-reference/field/field-opcodes/104-salarydispoff/
---

# SALARYDISPOFF: pay message off

Hides the message shown when the SeeD pay arrives. The money is still paid.

| | |
|---|---|
| **Opcode** | `0x104` |
| **Category** | SeeD rank |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 3 times in 3 fields |

## Example

From `gmmoni1`:

```
SALARYDISPOFF
```

## See also

[SALARYDISPON](../105-salarydispon/), [SALARYOFF](../102-salaryoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SALARYDISPOFF` | 0x51DBF0 | Opcode handler |
