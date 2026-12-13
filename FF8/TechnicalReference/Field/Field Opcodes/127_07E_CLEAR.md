---
layout: default
parent: Field Opcodes
title: 07E_CLEAR
nav_order: 127
permalink: /technical-reference/field/field-opcodes/07e-clear/
---

# CLEAR: clear the variables

Sets the story variables to 0. Used when a new game starts.

| | |
|---|---|
| **Opcode** | `0x07E` |
| **Category** | Stack and variables |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 15 times in 10 fields |

## Description

It clears the 1,024 bytes of variables 256 to 1279: story progress, events and temporary variables. Variables 0 to 255, which hold things like the step counter and the draw points, are kept, and so are the party and the items.

## Example

From `bgmast_6`:

```
CLEAR
```

## See also

[POPM_B](../00b-popm-b/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CLEAR` | 0x51D8B0 | Opcode handler |
