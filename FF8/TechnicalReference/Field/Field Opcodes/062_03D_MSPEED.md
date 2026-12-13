---
layout: default
parent: Field Opcodes
title: 03D_MSPEED
nav_order: 62
permalink: /technical-reference/field/field-opcodes/03d-mspeed/
---

# MSPEED: set movement speed

Sets how fast the entity moves.

| | |
|---|---|
| **Opcode** | `0x03D` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 4,126 times in 474 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Speed** | 256 is 1 world unit per frame | `0` to `341632` |

## Description

The speed also chooses the animation: below 2,696 the entity walks, from 2,696 it runs (see [BASEANIME](../02c-baseanime/)). The player walks at 2,696 and runs at 7,929.

## Example

From `bdenter1`:

```
PSHN_L 2669  # Speed
MSPEED
```

## See also

[MOVE](../03e-move/), [MACCEL](../123-maccel/), [MLIMIT](../124-mlimit/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MSPEED` | 0x5233E0 | Opcode handler |
