---
layout: default
parent: Field Opcodes
title: 048_MESSYNC
nav_order: 73
permalink: /technical-reference/field/field-opcodes/048-messync/
---

# MESSYNC: wait for a message

Lets the player close a message shown by [MES](../047-mes/) or [AMES](../065-ames/), and waits for it.

| | |
|---|---|
| **Opcode** | `0x048` |
| **Category** | Messages |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Waits until the window is closed |
| **Used by the game** | 786 times in 191 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Window** | Message window, 0 to 7 | `0`, `1`, `2`, `3`, `4`, `5` |

## Description

Without it, the player cannot close those messages. Use [WINCLOSE](../04c-winclose/) to close them without the player.

## Example

From `bchtl1a`:

```
PSHN_L 1  # Window
MESSYNC
```

## See also

[MES](../047-mes/), [AMES](../065-ames/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MESSYNC` | 0x529900 | Opcode handler |
