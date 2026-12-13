---
layout: default
parent: Field Opcodes
title: 14A_PUSHANIME
nav_order: 331
permalink: /technical-reference/field/field-opcodes/14a-pushanime/
---

# PUSHANIME: save the animation

Remembers the current animation of the entity, with its frame, speed and mode.

| | |
|---|---|
| **Opcode** | `0x14A` |
| **Category** | Animation |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 13 times in 6 fields |

## Description

[POPANIME](../14b-popanime/) goes back to it. Only one animation can be saved for each entity.

## Example

From `bgkote_5`:

```
PUSHANIME
```

## See also

[POPANIME](../14b-popanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PUSHANIME` | 0x526390 | Opcode handler |
