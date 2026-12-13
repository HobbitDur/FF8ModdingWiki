---
layout: default
parent: Field Opcodes
title: 02D_ANIME
nav_order: 46
permalink: /technical-reference/field/field-opcodes/02d-anime/
---

# ANIME: play an animation

Plays an animation, then goes back to its idle animation. The script waits for the end.

| | |
|---|---|
| **Opcode** | `0x02D` |
| **Category** | Animation |
| **Inline argument** | Animation |
| **Stack** | unchanged |
| **Script flow** | Waits until the animation ends, then continues on the next frame |
| **Used by the game** | 1,256 times in 216 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Animation** | Animation ID of the model | `0` to `57` |

## Description

| | Goes back to idle | Holds the last frame | Loops |
|---|---|---|---|
| Waits for the end | [ANIME](../02d-anime/) | [ANIMEKEEP](../02e-animekeep/) | |
| Waits, frame range | [CANIME](../02f-canime/) | [CANIMEKEEP](../030-canimekeep/) | |
| Does not wait | [RANIME](../031-ranime/) | [RANIMEKEEP](../032-ranimekeep/) | [RANIMELOOP](../035-ranimeloop/) |
| Does not wait, frame range | [RCANIME](../033-rcanime/) | [RCANIMEKEEP](../034-rcanimekeep/) | [RCANIMELOOP](../036-rcanimeloop/) |

The speed is set by [ANIMESPEED](../0e7-animespeed/).

## Example

From `bccent_1`:

```
ANIME 5  # Animation
```

## See also

[ANIMESYNC](../044-animesync/), [ANIMESPEED](../0e7-animespeed/), [BASEANIME](../02c-baseanime/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ANIME` | 0x526570 | Opcode handler |
| `Field_CharaSetModelAnimation` | 0x532890 | Starts an animation of a model |
