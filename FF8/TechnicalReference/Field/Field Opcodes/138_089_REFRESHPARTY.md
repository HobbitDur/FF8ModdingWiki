---
layout: default
parent: Field Opcodes
title: 089_REFRESHPARTY
nav_order: 138
permalink: /technical-reference/field/field-opcodes/089-refreshparty/
---

# REFRESHPARTY: link the party to the field

Finds the entities of the current party members again.

| | |
|---|---|
| **Opcode** | `0x089` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 140 times in 55 fields |

## Description

Use it after changing the party during a field, so that the player controls the right entity and the right ones follow.

The game keeps several things separate:

| | Opcodes |
|---|---|
| Who the player can choose (the members shown in the PHS) | [ADDMEMBER](../08c-addmember/), [SUBMEMBER](../08d-submember/), [ISMEMBER](../08e-ismember/) |
| Who is in the party of three | [SETPARTY](../08a-setparty/), [ADDPARTY](../086-addparty/), [SUBPARTY](../087-subparty/), [CHANGEPARTY](../088-changeparty/), [ISPARTY](../08b-isparty/) |
| Which entities of the field follow the player | [REFRESHPARTY](../089-refreshparty/), [JOIN](../093-join/), [SPLIT](../0e6-split/), [FOLLOWON](../0ac-followon/), [FOLLOWOFF](../0ab-followoff/) |

## Example

From `bcgate1a`:

```
REFRESHPARTY
```

## See also

[SETPARTY](../08a-setparty/), [SETPC](../051-setpc/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_REFRESHPARTY` | 0x51E5D0 | Opcode handler |
| `Field_RelinkPartyEntities` | 0x52D050 | Links the party to the entities |
