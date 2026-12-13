---
layout: default
parent: Field Opcodes
title: 04C_WINCLOSE
nav_order: 77
permalink: /technical-reference/field/field-opcodes/04c-winclose/
---

# WINCLOSE: close a window

Closes a message window.

| | |
|---|---|
| **Opcode** | `0x04C` |
| **Category** | Messages |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Waits until the window has closed |
| **Used by the game** | 1,326 times in 250 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Window** | Message window, 0 to 7 | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7` |

## Example

From `bcform1a`:

```
PSHN_L 3  # Window
WINCLOSE
```

## See also

[AMES](../065-ames/), [RAMESW](../116-ramesw/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_WINCLOSE` | 0x529B60 | Opcode handler |
