---
layout: default
parent: Field Opcodes
title: 0B9_KILLTIMER
nav_order: 186
permalink: /technical-reference/field/field-opcodes/0b9-killtimer/
---

# KILLTIMER: stop the countdown

Stops the countdown timer and hides it.

| | |
|---|---|
| **Opcode** | `0x0B9` |
| **Category** | Countdown timer |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 140 times in 106 fields |

## Example

From `bccent1a`:

```
KILLTIMER
```

## See also

[DISPTIMER](../09d-disptimer/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_KILLTIMER` | 0x5217B0 | Opcode handler |
