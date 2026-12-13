---
layout: default
parent: Field Opcodes
title: 12B_MOVECANCEL
nav_order: 300
permalink: /technical-reference/field/field-opcodes/12b-movecancel/
---

# MOVECANCEL: stop the movement of an entity

Stops the movement of another entity, or of this one.

| | |
|---|---|
| **Opcode** | `0x12B` |
| **Category** | Movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 72 times in 36 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Entity** | ID of the entity to stop, pushed with [PSHAC](../013-pshac/) | entity IDs |

## Description

The entity stays where it is, with its idle animation. The script that was waiting for the end of the movement does not go on by itself: it still waits for an arrival.

## Example

From `ddsteam1`:

```
PSHN_L 0    # Entity
MOVECANCEL
```

## See also

[PMOVECANCEL](../12c-pmovecancel/), [MOVESYNC](../07d-movesync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MOVECANCEL` | 0x524620 | Opcode handler |
