---
layout: default
parent: Field Opcodes
title: 0E6_SPLIT
nav_order: 231
permalink: /technical-reference/field/field-opcodes/0e6-split/
---

# SPLIT: spread the party

Sends each of the three party members to a point. Used at the start of scenes.

| | |
|---|---|
| **Opcode** | `0x0E6` |
| **Category** | Party |
| **Inline argument** | none |
| **Stack** | pops 9 |
| **Script flow** | Waits until all have arrived |
| **Used by the game** | 90 times in 54 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X1** | Where the leader goes | `-4450` to `5199` (8% computed) |
| Stack 2 | **Y1** |  | `-7952` to `20140` (8% computed) |
| Stack 3 | **Z1** |  | `-6919` to `8341`, mostly `0`, `8341`, `348` (8% computed) |
| Stack 4 | **X2** | Where the second member goes | `-4450` to `5387` (6% computed) |
| Stack 5 | **Y2** |  | `-7519` to `20035` (7% computed) |
| Stack 6 | **Z2** |  | `-848` to `8341`, mostly `0`, `8341`, `348` (6% computed) |
| Stack 7 | **X3** | Where the third member goes | `-4450` to `5458` (6% computed) |
| Stack 8 | **Y3** |  | `-7149` to `19930` (7% computed) |
| Stack 9 (top) | **Z3** |  | `-848` to `8341`, mostly `0`, `8341`, `348` (6% computed) |

## Description

The scripts of the members who did not call the opcode are paused while they walk.

## Example

From `gwenter1`:

```
PSHN_L 119  # X1 (made negative below)
CAL NEG
PSHN_L 164  # Y1
PSHN_L 7    # Z1 (made negative below)
CAL NEG
PSHN_L 408  # X2 (made negative below)
CAL NEG
PSHN_L 50   # Y2 (made negative below)
CAL NEG
PSHN_L 10   # Z2 (made negative below)
CAL NEG
PSHN_L 99   # X3 (made negative below)
CAL NEG
PSHN_L 66   # Y3 (made negative below)
CAL NEG
PSHN_L 3    # Z3
SPLIT
```

## See also

[JOIN](../093-join/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SPLIT` | 0x525090 | Opcode handler |
| `Field_Party_StartSplitWalk` | 0x525560 | Starts the walk of a member |
