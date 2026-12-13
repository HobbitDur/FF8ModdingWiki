---
layout: default
parent: Field Opcodes
title: 02C_BASEANIME
nav_order: 45
permalink: /technical-reference/field/field-opcodes/02c-baseanime/
---

# BASEANIME: set base animations

Sets the idle, walk and run animations of the entity.

| | |
|---|---|
| **Opcode** | `0x02C` |
| **Category** | Animation |
| **Inline argument** | Idle |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 7,634 times in 866 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Idle** | Animation played when standing still | `0` to `31`, mostly `0`, `3`, `4` |
| Stack 1 (first pushed) | **Run** | Animation played when running | `0` to `33`, mostly `2`, `0`, `1` |
| Stack 2 (top) | **Walk** | Animation played when walking | `0` to `32`, mostly `1`, `0`, `4` |

## Description

The engine plays them by itself: the walk or run animation while the entity moves ([MOVE](../03e-move/)) and the idle one when it stops. [ANIME](../02d-anime/) and its variants return to the idle animation when they end.

## Example

From `bccent1a`:

```
PSHN_L 2     # Run
PSHN_L 1     # Walk
BASEANIME 0  # Idle
```

## See also

[LADDERANIME](../037-ladderanime/), [ANIMESTOP](../045-animestop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BASEANIME` | 0x51D9B0 | Opcode handler |
