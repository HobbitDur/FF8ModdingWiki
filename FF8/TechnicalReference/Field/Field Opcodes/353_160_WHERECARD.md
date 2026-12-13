---
layout: default
parent: Field Opcodes
title: 160_WHERECARD
nav_order: 353
permalink: /technical-reference/field/field-opcodes/160-wherecard/
---

# WHERECARD: find a rare card

Tells who has a rare card.

| | |
|---|---|
| **Opcode** | `0x160` |
| **Category** | Items, money and cards |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: [owner number](../13a-cardgame/#deck-id-owner-location), 240 for the player |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,197 times in 21 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Card** | Card ID, 77 to 109 | `77` to `109` |

## Description

For a normal card the result is always 0.

## Example

From `bcsta_1`:

```
PSHN_L 97  # Card
WHERECARD
```

## See also

[HOWMANYCARD](../15f-howmanycard/), [SETCARD](../15e-setcard/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_WHERECARD` | 0x522570 | Opcode handler |
| `GetRareCardLocation` | 0x534A20 | Finds the card |
