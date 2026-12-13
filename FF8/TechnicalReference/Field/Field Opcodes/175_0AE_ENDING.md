---
layout: default
parent: Field Opcodes
title: 0AE_ENDING
nav_order: 175
permalink: /technical-reference/field/field-opcodes/0ae-ending/
---

# ENDING: ending

Does nothing on PC and never continues.

| | |
|---|---|
| **Opcode** | `0x0AE` |
| **Category** | Script control |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Never continues: the script stays on this instruction |
| **Used by the game** | never |

## See also

[GAMEOVER](../0ad-gameover/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ENDING` | 0x523380 | Opcode handler |
