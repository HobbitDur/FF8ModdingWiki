---
layout: default
parent: Field Opcodes
title: 0B7_POLYCOLOR
nav_order: 184
permalink: /technical-reference/field/field-opcodes/0b7-polycolor/
---

# POLYCOLOR: set the model colour

Colours the model of this entity.

| | |
|---|---|
| **Opcode** | `0x0B7` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 62 times in 26 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Red** | 128 is the normal colour. Lower is darker, higher is brighter | `0` to `255`, mostly `0`, `70`, `128` (23% computed) |
| Stack 2 | **Green** |  | `0` to `255` (35% computed) |
| Stack 3 (top) | **Blue** |  | `0` to `255`, mostly `0`, `128`, `75` (23% computed) |

## Example

From `gfrich1a`:

```
PSHN_L 105  # Red
PSHN_L 200  # Green
PSHN_L 140  # Blue
POLYCOLOR
```

## See also

[POLYCOLORALL](../0b8-polycolorall/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_POLYCOLOR` | 0x526B00 | Opcode handler |
