---
layout: default
parent: Field Opcodes
title: 0C6_ALLSEPOSTRANS
nav_order: 199
permalink: /technical-reference/field/field-opcodes/0c6-allsepostrans/
---

# ALLSEPOSTRANS: fade the pan of all sounds

Moves every sound effect to the left or to the right little by little.

| | |
|---|---|
| **Opcode** | `0x0C6` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | once, in `doani2_2` |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Duration** | Number of frames | always `10` |
| Stack 2 (top) | **Pan** | Final pan: 0 left, 128 centre, 255 right | always `0` |

## Description

| | One channel | All channels |
|---|---|---|
| Volume | [SEVOL](../0c7-sevol/), [SEVOLTRANS](../0c8-sevoltrans/) | [ALLSEVOL](../0c3-allsevol/), [ALLSEVOLTRANS](../0c4-allsevoltrans/) |
| Pan | [SEPOS](../0c9-sepos/), [SEPOSTRANS](../0ca-sepostrans/) | [ALLSEPOS](../0c5-allsepos/), [ALLSEPOSTRANS](../0c6-allsepostrans/) |

## Notes

-   **Bug on PC:** the handler doubles the pan instead of the duration. 128 goes to the left instead of the centre, and the change takes half the time.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ALLSEPOSTRANS` | 0x520040 | Opcode handler |
| `Sfx_SetAllChannelsPanTrans` | 0x46BF30 | Changes the pan |
