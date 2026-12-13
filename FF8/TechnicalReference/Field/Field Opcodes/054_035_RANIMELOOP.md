---
layout: default
parent: Field Opcodes
title: 035_RANIMELOOP
nav_order: 54
permalink: /technical-reference/field/field-opcodes/035-ranimeloop/
---

# RANIMELOOP: loop an animation

Plays an animation, and repeats it. The script does not wait.

| | |
|---|---|
| **Opcode** | `0x035` |
| **Category** | Animation |
| **Inline argument** | Animation |
| **Stack** | unchanged |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 1,104 times in 251 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Animation** | Animation ID of the model | `0` to `40` |

## Description

| | Goes back to idle | Holds the last frame | Loops |
|---|---|---|---|
| Waits for the end | [ANIME](../02d-anime/) | [ANIMEKEEP](../02e-animekeep/) | |
| Waits, frame range | [CANIME](../02f-canime/) | [CANIMEKEEP](../030-canimekeep/) | |
| Does not wait | [RANIME](../031-ranime/) | [RANIMEKEEP](../032-ranimekeep/) | [RANIMELOOP](../035-ranimeloop/) |
| Does not wait, frame range | [RCANIME](../033-rcanime/) | [RCANIMEKEEP](../034-rcanimekeep/) | [RCANIMELOOP](../036-rcanimeloop/) |

Use [ANIMESYNC](../044-animesync/) later to wait for the end of the animation. The speed is set by [ANIMESPEED](../0e7-animespeed/).

## Example

From `bccent_1`:

```
RANIMELOOP 1  # Animation
```

## See also

[ANIMESYNC](../044-animesync/), [ANIMESPEED](../0e7-animespeed/), [BASEANIME](../02c-baseanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_RANIMELOOP` | 0x526A30 | Opcode handler |
| `Field_CharaSetModelAnimation` | 0x532890 | Starts an animation of a model |
