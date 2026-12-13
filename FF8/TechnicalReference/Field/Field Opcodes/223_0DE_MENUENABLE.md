---
layout: default
parent: Field Opcodes
title: 0DE_MENUENABLE
nav_order: 223
permalink: /technical-reference/field/field-opcodes/0de-menuenable/
---

# MENUENABLE: enable the menu

Lets the player open the menu.

| | |
|---|---|
| **Opcode** | `0x0DE` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 33 times in 24 fields |

## Example

From `bccent1a`:

```
MENUENABLE
```

## See also

[MENUDISABLE](../0df-menudisable/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUENABLE` | 0x521D00 | Opcode handler |
| `MENU_DISABLED` | 0x1CE4903 | 1 when the menu is disabled |
