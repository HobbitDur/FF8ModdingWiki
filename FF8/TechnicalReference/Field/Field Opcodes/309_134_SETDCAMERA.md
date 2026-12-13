---
layout: default
parent: Field Opcodes
title: 134_SETDCAMERA
nav_order: 309
permalink: /technical-reference/field/field-opcodes/134-setdcamera/
---

# SETDCAMERA: movie mask

Turns the mask that hides characters behind the picture of a movie on or off.

| | |
|---|---|
| **Opcode** | `0x134` |
| **Category** | Movies |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 3 times in 2 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Disabled** | 1 no mask (default), 0 use the [.msk file]({{ site.baseurl }}/technical-reference/field/field-file-format/mask-files/) | `0`, `1` |

## Description

Some movies play as a moving background while the characters walk. The mask tells which parts of the movie are in front of them.

## Example

From `glgatei2`:

```
PSHN_L 1    # Disabled
SETDCAMERA
```

## See also

[MOVIE](../04f-movie/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETDCAMERA` | 0x521930 | Opcode handler |
| `FieldMaskMskRelated` | 0x475300 | Draws the mask |
