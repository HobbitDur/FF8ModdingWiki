---
layout: default
parent: Field Opcodes
title: 136_GETCARD
nav_order: 311
permalink: /technical-reference/field/field-opcodes/136-getcard/
---

# GETCARD: give a card

Gives a Triple Triad card to the player.

| | |
|---|---|
| **Opcode** | `0x136` |
| **Category** | Items, money and cards |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: 0 if it worked, -1 if not |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 123 times in 14 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Card** | [Card ID]({{ site.baseurl }}/technical-reference/list/card-list/): 0 to 76 normal, 77 to 109 rare | `0` to `109` |

## Description

A rare card moves to the player from wherever it is. A normal card adds one copy, and fails at 100 copies.

## Example

From `bg2f_1`:

```
PSHN_L 3  # Card
GETCARD
```

## See also

[SETCARD](../15e-setcard/), [HOWMANYCARD](../15f-howmanycard/), [WHERECARD](../160-wherecard/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_GETCARD` | 0x5224D0 | Opcode handler |
| `AddCardToPlayerCollection` | 0x534840 | Gives the card |
