---
layout: default
parent: Field Opcodes
title: 0C4_ALLSEVOLTRANS
nav_order: 197
permalink: /technical-reference/field/field-opcodes/0c4-allsevoltrans/
---

# ALLSEVOLTRANS: fade the volume of all sounds

Changes the volume of every sound effect little by little.

| | |
|---|---|
| **Opcode** | `0x0C4` |
| **Category** | Sound effects |
| **Inline argument** | none |
| **Stack** | pops 2 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 47 times in 25 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **Duration** | Number of frames | `1` to `480`, mostly `30`, `180`, `60` |
| Stack 2 (top) | **Volume** | Final volume, 0 to 127 | `0`, `20`, `80`, `100`, `127` |

## Description

| | One channel | All channels |
|---|---|---|
| Volume | [SEVOL](../0c7-sevol/), [SEVOLTRANS](../0c8-sevoltrans/) | [ALLSEVOL](../0c3-allsevol/), [ALLSEVOLTRANS](../0c4-allsevoltrans/) |
| Pan | [SEPOS](../0c9-sepos/), [SEPOSTRANS](../0ca-sepostrans/) | [ALLSEPOS](../0c5-allsepos/), [ALLSEPOSTRANS](../0c6-allsepostrans/) |

## Example

From `titown4`:

```
PSHN_L 30      # Duration
PSHN_L 127     # Volume
ALLSEVOLTRANS
```

## Notes

-   **Bug on PC:** the handler doubles the volume instead of the duration. 0 and 127 work, but 80 gives 32, and the change takes half the time.

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ALLSEVOLTRANS` | 0x51FFD0 | Opcode handler |
| `Sfx_SetAllChannelsVolumeTrans` | 0x46BEC0 | Changes the volume |
