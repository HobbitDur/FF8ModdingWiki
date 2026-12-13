---
layout: default
parent: Field Opcodes
title: 039_SETLINE
nav_order: 58
permalink: /technical-reference/field/field-opcodes/039-setline/
---

# SETLINE: set a trigger line

Places the line that starts the scripts of a line entity when the player reaches it, and turns it on.

| | |
|---|---|
| **Opcode** | `0x039` |
| **Category** | Interaction |
| **Inline argument** | none |
| **Stack** | pops 6 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 1,106 times in 478 fields |

## Arguments

Push the stack values in this order: the last row is the top of the stack.

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack 1 (first pushed) | **X1** | First end of the line | `-9956` to `21000` |
| Stack 2 | **Y1** |  | `-32242` to `21038` |
| Stack 3 | **Z1** |  | `-8032` to `19559` |
| Stack 4 | **X2** | Other end of the line | `-10079` to `21000` |
| Stack 5 | **Y2** |  | `-32242` to `21032` |
| Stack 6 (top) | **Z2** |  | `-8032` to `19559` |

## Description

Only for line entities. The player is compared with the line each time they move. A line entity has these scripts after its first two:

| Script | Started when | Priority |
|---|---|---|
| 2 | Talk button pressed near the line | 7 |
| 3 | Pushing against the line | 6 |
| 4 | Crossing the line | 5 |
| 5 | On the line | 4 |
| 6 | Coming onto the line | 3 |
| 7 | Leaving the line | 2 |

Calling it again moves the line.

## Example

From `bghall3a`:

```
PSHN_L 5861  # X1
PSHN_L 5085  # Y1 (made negative below)
CAL NEG
PSHN_L 565   # Z1
PSHN_L 5104  # X2
PSHN_L 5862  # Y2 (made negative below)
CAL NEG
PSHN_L 566   # Z2
SETLINE
```

## See also

[LINEON](../03a-lineon/), [LINEOFF](../03b-lineoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETLINE` | 0x51DC30 | Opcode handler |
| `Field_Collision_UpdateLineTriggerFlags` | 0x4775C0 | Compares the player with the lines |
| `field_script_vm_run_frame` | 0x529FF0 | Starts the scripts |
