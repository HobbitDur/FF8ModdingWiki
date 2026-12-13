---
layout: default
parent: Field Opcodes
title: 04E_UCOFF
nav_order: 79
permalink: /technical-reference/field/field-opcodes/04e-ucoff/
---

# UCOFF: player control off

Takes control away from the player and disables the menu. Used at the start of every scene.

| | |
|---|---|
| **Opcode** | `0x04E` |
| **Category** | Player control |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 4,218 times in 761 fields |

## Description

The party members stop and go back to their idle animation, and no longer follow the player. Entities cannot be talked to. Messages still react to the buttons.

## Example

From `bccent1a`:

```
UCOFF
```

## See also

[UCON](../04d-ucon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_UCOFF` | 0x51DE90 | Opcode handler |
| `FIELD_USER_CONTROL_OFF` | 0x1D9D018 | 1 when the player has no control |
