---
layout: default
parent: Field Opcodes
title: 11A_MENUNORMAL
nav_order: 283
permalink: /technical-reference/field/field-opcodes/11a-menunormal/
---

# MENUNORMAL: open the menu

Opens the main menu.

| | |
|---|---|
| **Opcode** | `0x11A` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 7 times in 6 fields |

## Description

The script goes on when the player leaves the menu.

## Example

From `bgmd1_1`:

```
MENUNORMAL
```

## See also

[MENUENABLE](../0de-menuenable/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUNORMAL` | 0x521D10 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 5 asks for the menu |
