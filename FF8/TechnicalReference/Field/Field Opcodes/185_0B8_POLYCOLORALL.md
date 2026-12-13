---
layout: default
parent: Field Opcodes
title: 0B8_POLYCOLORALL
nav_order: 185
permalink: /technical-reference/field/field-opcodes/0b8-polycolorall/
---

# POLYCOLORALL: set the colour of all models

Colours the models of every entity of the field, to match its light.

| | |
|---|---|
| **Opcode** | `0x0B8` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 453 times in 448 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Red** | 128 is the normal colour. Lower is darker, higher is brighter | `128`, `190` |
| Stack 2 | **Green** |  | `128`, `160` |
| Stack 3 (top) | **Blue** |  | `128`, `150` |

## Example

From `dosea_2`:

```
PSHN_L 190    # Red
PSHN_L 160    # Green
PSHN_L 150    # Blue
POLYCOLORALL
```

## See also

[POLYCOLOR](../0b7-polycolor/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_POLYCOLORALL` | 0x526B80 | Opcode handler |
