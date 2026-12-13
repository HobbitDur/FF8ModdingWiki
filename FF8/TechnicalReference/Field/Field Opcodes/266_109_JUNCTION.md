---
layout: default
parent: Field Opcodes
title: 109_JUNCTION
nav_order: 266
permalink: /technical-reference/field/field-opcodes/109-junction/
---

# JUNCTION: Laguna dream

Starts or ends a Laguna dream.

| | |
|---|---|
| **Opcode** | `0x109` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 57 times in 16 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Mode** | 0 ends the dream, 1 starts it, 3 starts it and opens the junction exchange menu | `0`, `1`, `3` |

## Description

In a dream, Laguna, Kiros and Ward get what the party members have junctioned. The normal party is saved when the dream starts and comes back when it ends.

## Example

From `bvtr_2`:

```
PSHN_L 1  # Mode
JUNCTION
```

## See also

[SETPARTY](../08a-setparty/), [ADDPASTGIL](../152-addpastgil/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_JUNCTION` | 0x51EFB0 | Opcode handler |
| `goToLagunaDreamMode` | 0x4ACAE0 | Switches to the dream characters |
| `Party_SetupLagunaDreamParty` | 0x4ACF50 | Prepares the dream party |
