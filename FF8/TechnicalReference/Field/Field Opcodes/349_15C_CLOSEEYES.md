---
layout: default
parent: Field Opcodes
title: 15C_CLOSEEYES
nav_order: 349
permalink: /technical-reference/field/field-opcodes/15c-closeeyes/
---

# CLOSEEYES: close the eyes

Closes the eyes of the model.

| | |
|---|---|
| **Opcode** | `0x15C` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 6 times in 5 fields |

## Description

Only for models whose face has an eye texture: the main characters.

## Example

From `bghoke_2`:

```
CLOSEEYES
```

## See also

[OPENEYES](../15b-openeyes/), [BLINKEYES](../15d-blinkeyes/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_CLOSEEYES` | 0x526280 | Opcode handler |
| `field_copy_texture_sub_531CF0` | 0x532340 | Changes the eye texture (commands 39, 46 and 47) |
