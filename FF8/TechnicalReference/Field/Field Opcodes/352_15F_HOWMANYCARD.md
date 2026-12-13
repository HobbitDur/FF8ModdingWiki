---
layout: default
parent: Field Opcodes
title: 15F_HOWMANYCARD
nav_order: 352
permalink: /technical-reference/field/field-opcodes/15f-howmanycard/
---

# HOWMANYCARD: count a card

Counts how many copies of a card the player has.

| | |
|---|---|
| **Opcode** | `0x15F` |
| **Category** | Items, money and cards |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: number of copies, or -1 if the player never had the card |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `tipub1` |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Card** | [Card ID]({{ site.baseurl }}/technical-reference/list/card-list/): 0 to 76 normal, 77 to 109 rare | always `12` |

## Description

For a rare card, the result is 1 if the player has it and 0 if someone else does.

## Example

From `tipub1`:

```
PSHN_L 12    # Card
HOWMANYCARD
```

## See also

[WHERECARD](../160-wherecard/), [GETCARD](../136-getcard/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_HOWMANYCARD` | 0x522540 | Opcode handler |
| `GetOwnedCardCount` | 0x534950 | Counts the card |
