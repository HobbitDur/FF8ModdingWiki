---
layout: default
parent: Field Opcodes
title: 0C5_ALLSEPOS
nav_order: 198
permalink: /technical-reference/field/field-opcodes/0c5-allsepos/
---

# ALLSEPOS: set the pan of all sounds

Sets the left and right balance of every sound effect.

| | |
|---|---|
| **Opcode** | `0x0C5` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | never |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Pan** | 0 left, 128 centre, 255 right | – |

## Description

| | One channel | All channels |
|---|---|---|
| Volume | [SEVOL](../0c7-sevol/), [SEVOLTRANS](../0c8-sevoltrans/) | [ALLSEVOL](../0c3-allsevol/), [ALLSEVOLTRANS](../0c4-allsevoltrans/) |
| Pan | [SEPOS](../0c9-sepos/), [SEPOSTRANS](../0ca-sepostrans/) | [ALLSEPOS](../0c5-allsepos/), [ALLSEPOSTRANS](../0c6-allsepostrans/) |

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ALLSEPOS` | 0x520010 | Opcode handler |
| `Sfx_SetAllChannelsPan` | 0x46BF00 | Sets the pan |
