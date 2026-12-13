---
layout: default
parent: Field Opcodes
title: 0C3_ALLSEVOL
nav_order: 196
permalink: /technical-reference/field/field-opcodes/0c3-allsevol/
---

# ALLSEVOL: set the volume of all sounds

Sets the volume of every sound effect.

| | |
|---|---|
| **Opcode** | `0x0C3` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 7 times in 4 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Volume** | 0 to 127 | `0`, `2`, `127` |

## Description

| | One channel | All channels |
|---|---|---|
| Volume | [SEVOL](../0c7-sevol/), [SEVOLTRANS](../0c8-sevoltrans/) | [ALLSEVOL](../0c3-allsevol/), [ALLSEVOLTRANS](../0c4-allsevoltrans/) |
| Pan | [SEPOS](../0c9-sepos/), [SEPOSTRANS](../0ca-sepostrans/) | [ALLSEPOS](../0c5-allsepos/), [ALLSEPOSTRANS](../0c6-allsepostrans/) |

## Example

From `bgpaty_1`:

```
PSHN_L 127  # Volume
ALLSEVOL
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ALLSEVOL` | 0x51FFA0 | Opcode handler |
| `Sfx_SetAllChannelsVolumeNow` | 0x46B420 | Sets the volume |
