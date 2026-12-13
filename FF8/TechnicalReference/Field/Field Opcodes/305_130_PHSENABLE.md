---
layout: default
parent: Field Opcodes
title: 130_PHSENABLE
nav_order: 305
permalink: /technical-reference/field/field-opcodes/130-phsenable/
---

# PHSENABLE: allow changing the party

Allows or forbids changing the party from the menu.

| | |
|---|---|
| **Opcode** | `0x130` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 167 times in 72 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Allowed** | 1 allows it, 0 forbids it | `0`, `1` |

## Description

It is forbidden again each time the player enters a field. Nothing happens if [PHSPOWER](../138-phspower/) has turned the function off.

## Example

From `bchtr_1`:

```
PSHN_L 1   # Allowed
PHSENABLE
```

## See also

[PHSPOWER](../138-phspower/), [SAVEENABLE](../12f-saveenable/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PHSENABLE` | 0x522280 | Opcode handler |
