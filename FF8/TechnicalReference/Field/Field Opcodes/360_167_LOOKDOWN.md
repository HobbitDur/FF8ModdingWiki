---
layout: default
parent: Field Opcodes
title: 167_LOOKDOWN
nav_order: 360
permalink: /technical-reference/field/field-opcodes/167-lookdown/
---

# LOOKDOWN: look down

Makes the entity look down, in 30 frames.

| | |
|---|---|
| **Opcode** | `0x167` |
| **Category** | Head movement |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 9 times in 4 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Side** | 0 straight, 1 to the right, 2 to the left | `0`, `1` |

## Description

The script does not wait. It turns a single joint of the model and is not linked to the other head opcodes. Its original name is not in the executable: LOOKDOWN follows the names of the other opcodes. Older documentation and tools call it UNKNOWN2.

## Example

From `titown3`:

```
PSHN_L 1  # Side
LOOKDOWN
```

## Notes

-   Only used in Timber (`titown3`, `titown4`, `titown6`).

## See also

[LOOKUP](../168-lookup/), [FACEDIRI](../108-facediri/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_LOOKDOWN` | 0x529EF0 | Opcode handler |
| `Field_CharaStartJointPose` | 0x532180 | Turns a joint of the model |
