---
layout: default
parent: Field Opcodes
title: 0E7_ANIMESPEED
nav_order: 232
permalink: /technical-reference/field/field-opcodes/0e7-animespeed/
---

# ANIMESPEED: set animation speed

Sets the speed of the animations of the entity.

| | |
|---|---|
| **Opcode** | `0x0E7` |
| **Category** | Animation |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,120 times in 175 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Speed** | 16 is the normal speed, one animation frame for each frame of the game. 8 is half, 32 double | `4` to `64`, mostly `16`, `32`, `8` |

## Description

It stays until it is changed again.

## Example

From `bccent1a`:

```
PSHN_L 16   # Speed
ANIMESPEED
```

## See also

[ANIME](../02d-anime/), [BASEANIME](../02c-baseanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ANIMESPEED` | 0x5264A0 | Opcode handler |
