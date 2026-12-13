---
layout: default
parent: Field Opcodes
title: 04B_WINSIZE
nav_order: 76
permalink: /technical-reference/field/field-opcodes/04b-winsize/
---

# WINSIZE: set the window size

Sets the position and size of a message window, for [MESW](../046-mesw/), [MES](../047-mes/) and [ASK](../04a-ask/).

| | |
|---|---|
| **Opcode** | `0x04B` |
| **Category** | Messages |
| **Inline argument** | none |
| **Stack** | pops 5 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 4 times in 3 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Window** | Message window, 0 to 7. Several can be open at the same time | `0`, `1` |
| Stack 2 | **X** | Left of the window, on a 320 x 224 screen | `0`, `60`, `80` |
| Stack 3 | **Y** | Top of the window | `0`, `8`, `200` |
| Stack 4 | **Width** |  | `91`, `127`, `167` |
| Stack 5 (top) | **Height** |  | `62`, `64`, `87` |

## Description

The window is moved to stay on the screen, 8 pixels from the edges. If the window is open, the script waits until it closes.

The opcodes starting with `A` ([AMESW](../064-amesw/), [AMES](../065-ames/), [AASK](../06f-aask/)) compute their own size and ignore this one.

## Example

From `bgroad_6`:

```
PSHN_L 1    # Window
PSHN_L 80   # X
PSHN_L 8    # Y
PSHN_L 127  # Width
PSHN_L 62   # Height
WINSIZE
```

## See also

[MESW](../046-mesw/), [MES](../047-mes/), [ASK](../04a-ask/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_WINSIZE` | 0x529A20 | Opcode handler |
