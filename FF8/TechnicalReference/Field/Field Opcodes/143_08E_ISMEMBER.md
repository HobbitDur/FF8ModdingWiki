---
layout: default
parent: Field Opcodes
title: 08E_ISMEMBER
nav_order: 143
permalink: /technical-reference/field/field-opcodes/08e-ismember/
---

# ISMEMBER: is in the group

Tests whether a character is available, even if they are not in the party of three.

| | |
|---|---|
| **Opcode** | `0x08E` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Result** | register 0: 0 if not available, another value if available |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Character** | Character ID: 0 Squall, 1 Zell, 2 Irvine, 3 Quistis, 4 Rinoa, 5 Selphie, 6 Seifer, 7 Edea, 8 Laguna, 9 Kiros, 10 Ward | – |

## Description

The game keeps several things separate:

| | Opcodes |
|---|---|
| Who the player can choose (the members shown in the PHS) | [ADDMEMBER](../08c-addmember/), [SUBMEMBER](../08d-submember/), [ISMEMBER](../08e-ismember/) |
| Who is in the party of three | [SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/), [SUBPARTY](../087-subparty/), [CHANGEPARTY](../088-changeparty/), [ISPARTY](../08b-isparty/) |
| Which entities of the field follow the player | [REFRESHPARTY](../089-refreshparty/), [JOIN](../093-join/), [SPLIT](../0e6-split/), [FOLLOWON](../0ac-followon/), [FOLLOWOFF](../0ab-followoff/) |

## Notes

-   The result is 1 for characters 0 to 7, but 1, 2 or 4 for Laguna, Kiros and Ward.

## See also

[ISPARTY](../08b-isparty/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ISMEMBER` | 0x51E7D0 | Opcode handler |
