---
layout: default
parent: Field Opcodes
title: 0CB_SETBATTLEMUSIC
nav_order: 204
permalink: /technical-reference/field/field-opcodes/0cb-setbattlemusic/
---

# SETBATTLEMUSIC: set the battle music

Chooses the music of the next battles.

| | |
|---|---|
| **Opcode** | `0x0CB` |
| **Category** | Music |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 110 times in 63 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Music** | Music number | `1`, `5`, `13`, `59`, `62`, `93` |

## Description

Any music of the game works. The most common ones:

| Music | Title |
|---|---|
| 5 | Don't be Afraid (normal battle) |
| 12 | Don't be Afraid, with the X-ATM092 introduction |
| 13 | Force Your Way (boss) |
| 59 | Only a Plank Between One and Perdition |
| 62 | The Man with the Machine Gun (Laguna) |
| 73 | Premonition (sorceress) |
| 76 | Maybe I'm a Lion (Griever) |
| 90 | The Legendary Beast |
| 93 | The Extreme (last battle) |

## Example

From `bchtl1a`:

```
PSHN_L 5        # Music
SETBATTLEMUSIC
```

## See also

[BATTLE](../069-battle/), [BATTLEMODE](../0cc-battlemode/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETBATTLEMUSIC` | 0x51F700 | Opcode handler |
| `SmBattleSound` | 0x52CE30 | Starts the battle music |
