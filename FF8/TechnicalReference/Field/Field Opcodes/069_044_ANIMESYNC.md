---
layout: default
parent: Field Opcodes
title: 044_ANIMESYNC
nav_order: 69
permalink: /technical-reference/field/field-opcodes/044-animesync/
---

# ANIMESYNC: wait for the animation

Waits until the current animation of the entity has ended.

| | |
|---|---|
| **Opcode** | `0x044` |
| **Category** | Animation |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the animation ends |
| **Used by the game** | 5,626 times in 482 fields |

## Description

Used after [RANIME](../031-ranime/) and the other opcodes that do not wait. For a looping animation, it waits until the end of the current loop.

## Example

From `bccent1a`:

```
ANIMESYNC
```

## See also

[RANIME](../031-ranime/), [RANIMEKEEP](../032-ranimekeep/), [RANIMELOOP](../035-ranimeloop/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_ANIMESYNC` | 0x5264D0 | Opcode handler |
