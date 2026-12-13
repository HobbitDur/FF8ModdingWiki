---
layout: default
parent: Field Opcodes
title: 0AD_GAMEOVER
nav_order: 174
permalink: /technical-reference/field/field-opcodes/0ad-gameover/
---

# GAMEOVER: end the game

Ends the game and goes back to the title screen.

| | |
|---|---|
| **Opcode** | `0x0AD` |
| **Category** | Script control |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Never continues |
| **Used by the game** | 6 times in 5 fields |

## Description

It does not show the Game Over picture by itself: the field `gover` does, and its script ends with this opcode.

## Example

From `gover`:

```
GAMEOVER
```

## Notes

-   Some scripts push a 1 before it. The opcode does not read it.

## See also

[ENDING](../0ae-ending/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_GAMEOVER` | 0x523370 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next |
