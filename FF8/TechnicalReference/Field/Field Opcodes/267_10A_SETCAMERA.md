---
layout: default
parent: Field Opcodes
title: 10A_SETCAMERA
nav_order: 267
permalink: /technical-reference/field/field-opcodes/10a-setcamera/
---

# SETCAMERA: choose the camera

Chooses which camera of the field is used.

| | |
|---|---|
| **Opcode** | `0x10A` |
| **Category** | Camera scrolling |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 88 times in 42 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Camera** | Index of the camera in the [.ca file]({{ site.baseurl }}/technical-reference/field/field-file-format/field-camera/), 0 to 3 | `0`, `1` |

## Description

Some fields have a second camera for close-up views.

## Example

From `bgmast_5`:

```
PSHN_L 1   # Camera
SETCAMERA
```

## See also

[DSCROLL](../071-dscroll/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SETCAMERA` | 0x5218E0 | Opcode handler |
