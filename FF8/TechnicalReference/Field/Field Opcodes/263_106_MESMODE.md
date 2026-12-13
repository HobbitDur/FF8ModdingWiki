---
layout: default
parent: Field Opcodes
title: 106_MESMODE
nav_order: 263
permalink: /technical-reference/field/field-opcodes/106-mesmode/
---

# MESMODE: set the window style

Sets how the next messages of a window look.

| | |
|---|---|
| **Opcode** | `0x106` |
| **Category** | Messages |
| **Inline argument** | none |
| **Stack** | pops 3 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,343 times in 357 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Window** | Message window, 0 to 7. Several can be open at the same time | `0`, `1`, `2`, `3`, `4`, `5`, `6` |
| Stack 2 | **Style** | 0 normal window, 1 transparent window, 2 text without window | `0`, `1`, `2` |
| Stack 3 (top) | **Text brightness** | 4096 is the normal one, 0 is black | `1500`, `2000`, `2048`, `3000`, `3072`, `4096` |

## Description

The style stays until it is changed again.

## Example

From `bdenter1`:

```
PSHN_L 4     # Window
PSHN_L 1     # Style
PSHN_L 4096  # Text brightness
MESMODE
```

## See also

[AMESW](../064-amesw/), [SETMESSPEED](../05f-setmesspeed/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MESMODE` | 0x528D80 | Opcode handler |
| `Text_SetWindowFlags` | 0x4A0700 | Sets the style |
