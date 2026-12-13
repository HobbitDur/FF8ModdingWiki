---
layout: default
parent: Field Opcodes
title: 15A_MENUTUTO
nav_order: 347
permalink: /technical-reference/field/field-opcodes/15a-menututo/
---

# MENUTUTO: open the tutorial menu

Opens the Tutorial menu.

| | |
|---|---|
| **Opcode** | `0x15A` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 2 times in 1 field |

## Description

The script goes on when the player leaves the menu. Used by the study panel of the classroom.

## Example

From `bgroom_5`:

```
MENUTUTO
```

## See also

[SHOWTUTORIAL](../177-showtutorial/), [MENUTIPS](../156-menutips/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUTUTO` | 0x522010 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 5 asks for the menu |
