---
layout: default
parent: Field Opcodes
title: 15E_SETCARD
nav_order: 351
permalink: /technical-reference/field/field-opcodes/15e-setcard/
---

# SETCARD: move a card

Moves a Triple Triad card to someone.

| | |
|---|---|
| **Opcode** | `0x15E` |
| **Category** | Items, money and cards |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Result** | register 0: 0 if it worked, -1 if not |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 141 times in 14 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Owner** | [Owner number](../13a-cardgame/#deck-id-owner-location). 240 is the player | `1` to `213`, mostly `1`, `72`, `23` (24% computed) |
| Stack 2 (top) | **Card** | [Card ID]({{ site.baseurl }}/technical-reference/list/card-list/): 0 to 76 normal, 77 to 109 rare | `77` to `109` (12% computed) |

## Description

| Card | Owner 240 | Another owner |
|---|---|---|
| Rare | The player gets the card | That character gets the card |
| Normal | Adds one copy, fails at 100 | Removes one copy, fails at 0 |

Used for the Queen of Cards and the CC Group.

## Example

From `eapod1`:

```
PSHN_L 1   # Owner
PSHN_L 97  # Card
SETCARD
```

## Notes

-   Prefer [GETCARD](../136-getcard/) to give a card. `SETCARD` does not record that the player has owned it: [HOWMANYCARD](../15f-howmanycard/) then returns -1 for a card never owned before, normal or rare.

## See also

[GETCARD](../136-getcard/), [WHERECARD](../160-wherecard/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETCARD` | 0x522500 | Opcode handler |
| `MoveCardToLocation` | 0x5347F0 | Moves the card |
