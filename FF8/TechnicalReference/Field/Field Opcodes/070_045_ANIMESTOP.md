---
layout: default
parent: Field Opcodes
title: 045_ANIMESTOP
nav_order: 70
permalink: /technical-reference/field/field-opcodes/045-animestop/
---

# ANIMESTOP: stop the animation

Stops the current animation and goes back to the idle one.

| | |
|---|---|
| **Opcode** | `0x045` |
| **Category** | Animation |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 37 times in 12 fields |

## Description

The idle animation is the one set by [BASEANIME](../02c-baseanime/).

## Example

From `cwwood1`:

```
ANIMESTOP
```

## See also

[BASEANIME](../02c-baseanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ANIMESTOP` | 0x5264F0 | Opcode handler |
