---
layout: default
parent: Field Opcodes
title: 12F_SAVEENABLE
nav_order: 304
permalink: /technical-reference/field/field-opcodes/12f-saveenable/
---

# SAVEENABLE: allow saving

Allows or forbids saving from the menu.

| | |
|---|---|
| **Opcode** | `0x12F` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 168 times in 77 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Allowed** | 1 allows it, 0 forbids it | `0`, `1` |

## Description

Saving is forbidden again each time the player enters a field.

## Example

From `bchtr_1`:

```
PSHN_L 1    # Allowed
SAVEENABLE
```

## See also

[MENUSAVE](../12e-menusave/), [PHSENABLE](../130-phsenable/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SAVEENABLE` | 0x5221B0 | Opcode handler |
