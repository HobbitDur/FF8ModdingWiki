---
layout: default
parent: Field Opcodes
title: 14B_POPANIME
nav_order: 332
permalink: /technical-reference/field/field-opcodes/14b-popanime/
---

# POPANIME: restore the animation

Goes back to the animation saved by [PUSHANIME](../14a-pushanime/).

| | |
|---|---|
| **Opcode** | `0x14B` |
| **Category** | Animation |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 13 times in 6 fields |

## Example

From `bgkote_5`:

```
POPANIME
```

## See also

[PUSHANIME](../14a-pushanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_POPANIME` | 0x5263F0 | Opcode handler |
