---
layout: default
parent: Field Opcodes
title: 0AB_FOLLOWOFF
nav_order: 172
permalink: /technical-reference/field/field-opcodes/0ab-followoff/
---

# FOLLOWOFF: stop following

This party member no longer follows the player.

| | |
|---|---|
| **Opcode** | `0x0AB` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 910 times in 157 fields |

## Description

The character stays where they are, with their idle animation. Nothing happens if the entity is not in the party.

## Example

From `bcform1a`:

```
FOLLOWOFF
```

## See also

[FOLLOWON](../0ac-followon/), [JOIN](../093-join/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_FOLLOWOFF` | 0x51EC30 | Opcode handler |
