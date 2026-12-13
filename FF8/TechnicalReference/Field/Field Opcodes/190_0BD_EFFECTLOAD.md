---
layout: default
parent: Field Opcodes
title: 0BD_EFFECTLOAD
nav_order: 190
permalink: /technical-reference/field/field-opcodes/0bd-effectload/
---

# EFFECTLOAD: load an ambient sound

Chooses the ambient sound bank of the field.

| | |
|---|---|
| **Opcode** | `0x0BD` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Waits until it is loaded |
| **Used by the game** | 402 times in 271 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Bank** | Index in the list of sound banks | `0` to `87` |

## Description

The choice is saved, so that it can be loaded again after a battle or the menu. On PC the loading functions are empty.

## Example

From `bvtr_1`:

```
PSHN_L 5    # Bank
EFFECTLOAD
```

## See also

[EFFECTPLAY2](../021-effectplay2/), [LOADSYNC](../0be-loadsync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_EFFECTLOAD` | 0x51FDE0 | Opcode handler |
| `FIELD_SOUND_BANK_NAMES` | 0xB8ED00 | List of bank names |
