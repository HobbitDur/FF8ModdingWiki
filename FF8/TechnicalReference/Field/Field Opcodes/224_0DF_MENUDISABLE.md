---
layout: default
parent: Field Opcodes
title: 0DF_MENUDISABLE
nav_order: 224
permalink: /technical-reference/field/field-opcodes/0df-menudisable/
---

# MENUDISABLE: disable the menu

Prevents the player from opening the menu.

| | |
|---|---|
| **Opcode** | `0x0DF` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 152 times in 64 fields |

## Description

The menu is enabled again by [MENUENABLE](../0de-menuenable/), by [UCON](../04d-ucon/), or when a field loads.

## Example

From `bccent1a`:

```
MENUDISABLE
```

## See also

[MENUENABLE](../0de-menuenable/), [UCOFF](../04e-ucoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MENUDISABLE` | 0x521CF0 | Opcode handler |
| `MENU_DISABLED` | 0x1CE4903 | 1 when the menu is disabled |
