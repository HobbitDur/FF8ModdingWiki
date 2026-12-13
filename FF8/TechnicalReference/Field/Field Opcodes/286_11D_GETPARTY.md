---
layout: default
parent: Field Opcodes
title: 11D_GETPARTY
nav_order: 286
permalink: /technical-reference/field/field-opcodes/11d-getparty/
---

# GETPARTY: get a party member

Reads which character is in a place of the party.

| | |
|---|---|
| **Opcode** | `0x11D` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: character ID, or 255 if the place is empty |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 37 times in 16 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Party slot** | 0, 1 or 2 | `0`, `1`, `2` |

## Description

See [ADDPARTY](../086-addparty/) for the list of characters.

## Example

From `bgmd2_4`:

```
PSHN_L 2  # Party slot
GETPARTY
```

## See also

[ISPARTY](../08b-isparty/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_GETPARTY` | 0x51E640 | Opcode handler |
