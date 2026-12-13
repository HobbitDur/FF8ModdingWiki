---
layout: default
parent: Field Opcodes
title: 138_PHSPOWER
nav_order: 313
permalink: /technical-reference/field/field-opcodes/138-phspower/
---

# PHSPOWER: turn the party menu on or off

Turns on or off the possibility of changing the party, everywhere in the game.

| | |
|---|---|
| **Opcode** | `0x138` |
| **Category** | Menu |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 28 times in 24 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **On** | 1 turns it on, 0 turns it off | `0`, `1` |

## Description

Used for long parts of the story where the party is fixed. [PHSENABLE](../130-phsenable/) then has no effect until it is turned on again.

## Example

From `bchtr_1`:

```
PSHN_L 1  # On
PHSPOWER
```

## See also

[PHSENABLE](../130-phsenable/), [HOLD](../131-hold/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PHSPOWER` | 0x522230 | Opcode handler |
