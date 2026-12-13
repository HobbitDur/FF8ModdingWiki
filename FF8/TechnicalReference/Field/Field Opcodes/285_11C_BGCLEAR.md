---
layout: default
parent: Field Opcodes
title: 11C_BGCLEAR
nav_order: 285
permalink: /technical-reference/field/field-opcodes/11c-bgclear/
---

# BGCLEAR: clear the screen

Clears the screen before each frame is drawn.

| | |
|---|---|
| **Opcode** | `0x11C` |
| **Category** | Background |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 12 times in 12 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Clear** | 1 clears the screen, 0 does not (default) | always `1` |

## Description

Needed where the background does not cover the whole screen. Without it, the old frame stays visible in the holes.

## Example

From `bggate_1`:

```
PSHN_L 1  # Clear
BGCLEAR
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BGCLEAR` | 0x5216B0 | Opcode handler |
| `FIELD_CLEAR_SCREEN_EACH_FRAME` | 0x1CE490A | 1 when the screen is cleared |
