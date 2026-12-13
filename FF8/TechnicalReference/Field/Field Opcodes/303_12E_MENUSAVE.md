---
layout: default
parent: Field Opcodes
title: 12E_MENUSAVE
nav_order: 303
permalink: /technical-reference/field/field-opcodes/12e-menusave/
---

# MENUSAVE: open the save menu

Opens the save menu.

| | |
|---|---|
| **Opcode** | `0x12E` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 7 times in 4 fields |

## Description

The script goes on when the player leaves the menu.

## Example

From `bgmast_6`:

```
MENUSAVE
```

## See also

[SAVEENABLE](../12f-saveenable/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUSAVE` | 0x522190 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 5 asks for the menu |
