---
layout: default
parent: Field Opcodes
title: 12D_ACTORMODE
nav_order: 302
permalink: /technical-reference/field/field-opcodes/12d-actormode/
---

# ACTORMODE: transparency and gunblade

Makes the model of this entity semi-transparent, or hides the gunblade it holds.

| | |
|---|---|
| **Opcode** | `0x12D` |
| **Category** | Model |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 103 times in 36 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Mode** | See the table below | `0`, `1`, `2`, `3` |

## Description

| Mode | Effect |
|---|---|
| 0 | Makes the model semi-transparent |
| 1 | Makes the model opaque |
| 2 | Shows the gunblade |
| 3 | Hides the gunblade |

Mode 3 stops drawing the part of the model attached to one joint, named in the [model header]({{ site.baseurl }}/technical-reference/field/field-file-format/field-character-models/) (`0x3C`, third byte). Among the main characters, only five models have such a part: Squall holding his gunblade (`d006`, `d007`) and Seifer holding his (`d034`, `d035`, `d037`). On other models, modes 2 and 3 change nothing.

All 16 uses of mode 3 in the game are on those models, and nearly all of those scenes use mode 2 to show the weapon again.

## Example

From `bg2f_2`:

```
PSHN_L 3   # Mode
ACTORMODE
```

## Notes

-   [HIDE](../061-hide/) and [SHOW](../060-show/) overwrite the same byte: after them, the gunblade is visible again.

## See also

[POLYCOLOR](../0b7-polycolor/), [HIDE](../061-hide/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ACTORMODE` | 0x51F1F0 | Opcode handler |
| `field_copy_texture_sub_531CF0` | 0x532340 | Changes the model: command 15 for modes 0 and 1, 34 for mode 2, 33 for mode 3 |
| `Field_CharaProjectAndDrawModel` | 0x530C30 | Draws the model, without the hidden part |
