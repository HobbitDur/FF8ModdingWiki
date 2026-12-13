---
layout: default
parent: Field Opcodes
title: 15B_OPENEYES
nav_order: 348
permalink: /technical-reference/field/field-opcodes/15b-openeyes/
---

# OPENEYES: open the eyes

Keeps the eyes of the model open. They no longer blink.

| | |
|---|---|
| **Opcode** | `0x15B` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Description

Only for models whose face has an eye texture: the main characters.

## See also

[CLOSEEYES](../15c-closeeyes/), [BLINKEYES](../15d-blinkeyes/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_OPENEYES` | 0x526240 | Opcode handler |
| `field_copy_texture_sub_531CF0` | 0x532340 | Changes the eye texture (commands 39, 46 and 47) |
