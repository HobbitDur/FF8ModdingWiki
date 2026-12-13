---
layout: default
parent: Field Opcodes
title: 11B_MENUPHS
nav_order: 284
permalink: /technical-reference/field/field-opcodes/11b-menuphs/
---

# MENUPHS: open the party menu

Opens the PHS menu, where the player chooses the party.

| | |
|---|---|
| **Opcode** | `0x11B` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 50 times in 37 fields |

## Description

The script goes on when the player leaves the menu. Use [REFRESHPARTY](../089-refreshparty/) afterwards.

## Example

From `bccent1a`:

```
MENUPHS
```

## See also

[HOLD](../131-hold/), [PHSPOWER](../138-phspower/), [REFRESHPARTY](../089-refreshparty/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUPHS` | 0x521D40 | Opcode handler |
| `globalFieldNextModuleID` | 0x1CE4760 | Where to go next: 5 asks for the menu |
