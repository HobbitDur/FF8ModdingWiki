---
layout: default
parent: Field Opcodes
title: 032_RANIMEKEEP
nav_order: 51
permalink: /technical-reference/field/field-opcodes/032-ranimekeep/
---

# RANIMEKEEP: start an animation and hold it

Plays an animation, then stays on the last frame. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x032` |
| **Category** | Animation |
| **Inline argument** | Animation |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 5,962 times in 465 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Animation** | Animation ID of the model | `0` to `38`, mostly `3`, `4`, `5` |

## Description

| | Goes back to idle | Holds the last frame | Loops |
|---|---|---|---|
| Waits for the end | [ANIME](../02d-anime/) | [ANIMEKEEP](../02e-animekeep/) | |
| Waits, frame range | [CANIME](../02f-canime/) | [CANIMEKEEP](../030-canimekeep/) | |
| Does not wait | [RANIME](../031-ranime/) | [RANIMEKEEP](../032-ranimekeep/) | [RANIMELOOP](../035-ranimeloop/) |
| Does not wait, frame range | [RCANIME](../033-rcanime/) | [RCANIMEKEEP](../034-rcanimekeep/) | [RCANIMELOOP](../036-rcanimeloop/) |

Use [ANIMESYNC](../044-animesync/) later to wait for the end of the animation. The speed is set by [ANIMESPEED](../0e7-animespeed/).

## Example

From `bccent1a`:

```
RANIMEKEEP 3  # Animation
```

## See also

[ANIMESYNC](../044-animesync/), [ANIMESPEED](../0e7-animespeed/), [BASEANIME](../02c-baseanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RANIMEKEEP` | 0x526910 | Opcode handler |
| `Field_CharaSetModelAnimation` | 0x532890 | Starts an animation of a model |
