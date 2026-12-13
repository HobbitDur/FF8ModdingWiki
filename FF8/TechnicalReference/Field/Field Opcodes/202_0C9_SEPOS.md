---
layout: default
parent: Field Opcodes
title: 0C9_SEPOS
nav_order: 202
permalink: /technical-reference/field/field-opcodes/0c9-sepos/
---

# SEPOS: set the pan of a sound

Sets the left and right balance of a sound effect.

| | |
|---|---|
| **Opcode** | `0x0C9` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `gmpark1` |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Channel** | Channel mask, one bit for each channel. [SESTOP](../0cd-sestop/) and the volume opcodes use the same value | always `1` |
| Stack 2 (top) | **Pan** | 0 left, 128 centre, 255 right | always `196` |

## Description

| | One channel | All channels |
|---|---|---|
| Volume | [SEVOL](../0c7-sevol/), [SEVOLTRANS](../0c8-sevoltrans/) | [ALLSEVOL](../0c3-allsevol/), [ALLSEVOLTRANS](../0c4-allsevoltrans/) |
| Pan | [SEPOS](../0c9-sepos/), [SEPOSTRANS](../0ca-sepostrans/) | [ALLSEPOS](../0c5-allsepos/), [ALLSEPOSTRANS](../0c6-allsepostrans/) |

## Example

From `gmpark1`:

```
PSHN_L 1    # Channel
PSHN_L 196  # Pan
SEPOS
```

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SEPOS` | 0x520110 | Opcode handler |
| `Sfx_SetPan_Mask` | 0x46BDF0 | Sets the pan |
