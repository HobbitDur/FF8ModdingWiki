---
layout: default
parent: Field Opcodes
title: 132_MOVIECUT
nav_order: 307
permalink: /technical-reference/field/field-opcodes/132-moviecut/
---

# MOVIECUT: turn all movies off

Turns off every movie: [MOVIEREADY](../0a3-movieready/), [MOVIE](../04f-movie/) and [MOVIESYNC](../050-moviesync/) then do nothing.

| | |
|---|---|
| **Opcode** | `0x132` |
| **Category** | Movies |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2 times in 2 fields |

## Description

It is a debug opcode. It lasts until the player leaves the field: the setting is reset each time a field loads.

## Example

From `bgmast_6`:

```
MOVIECUT
```

## See also

[MOVIE](../04f-movie/), [BATTLECUT](../10b-battlecut/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MOVIECUT` | 0x51F600 | Opcode handler |
