---
layout: default
parent: Field Opcodes
title: 10B_BATTLECUT
nav_order: 268
permalink: /technical-reference/field/field-opcodes/10b-battlecut/
---

# BATTLECUT: turn all battles off

Turns off every battle: random ones and those started by [BATTLE](../069-battle/).

| | |
|---|---|
| **Opcode** | `0x10B` |
| **Category** | Battle |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 5 times in 5 fields |

## Description

It is a debug opcode: from then on [BATTLE](../069-battle/) does nothing and [BATTLEON](../06b-battleon/) has no effect. The setting is saved with the game, and no opcode turns the battles on again.

## Example

From `bgmast_6`:

```
BATTLECUT
```

## See also

[BATTLE](../069-battle/), [BATTLEOFF](../06c-battleoff/), [MOVIECUT](../132-moviecut/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_BATTLECUT` | 0x523350 | Opcode handler |
