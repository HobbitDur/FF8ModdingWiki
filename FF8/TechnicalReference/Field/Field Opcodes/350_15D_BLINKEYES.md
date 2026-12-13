---
layout: default
parent: Field Opcodes
title: 15D_BLINKEYES
nav_order: 350
permalink: /technical-reference/field/field-opcodes/15d-blinkeyes/
---

# BLINKEYES: blink

Makes the eyes of the model blink again, after [OPENEYES](../15b-openeyes/) or [CLOSEEYES](../15c-closeeyes/).

| | |
|---|---|
| **Opcode** | `0x15D` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Blinking** | Setting of the blinking. 128 by default | – |

## Description

Only for models whose face has an eye texture: the main characters. Models blink by default.

## See also

[OPENEYES](../15b-openeyes/), [CLOSEEYES](../15c-closeeyes/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BLINKEYES` | 0x5262C0 | Opcode handler |
| `field_copy_texture_sub_531CF0` | 0x532340 | Changes the eye texture (commands 39, 46 and 47) |
