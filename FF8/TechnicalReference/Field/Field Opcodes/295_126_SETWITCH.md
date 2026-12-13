---
layout: default
parent: Field Opcodes
title: 126_SETWITCH
nav_order: 295
permalink: /technical-reference/field/field-opcodes/126-setwitch/
---

# SETWITCH: Rinoa becomes a sorceress

Unlocks the Angel Wing limit break of Rinoa, or removes it.

| | |
|---|---|
| **Opcode** | `0x126` |
| **Category** | GF and story unlocks |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `rgair3` |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Unlocked** | 1 unlocks it, 0 removes it | always `1` |

## Description

The game uses it once, in the Ragnarok in space.

## Example

From `rgair3`:

```
PSHN_L 1  # Unlocked
SETWITCH
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETWITCH` | 0x523180 | Opcode handler |
| `SETWITCH` | 0x56DAA0 | Sets the flag |
