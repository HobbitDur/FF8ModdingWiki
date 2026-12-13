---
layout: default
parent: Field Opcodes
title: 056_SPUREADY
nav_order: 87
permalink: /technical-reference/field/field-opcodes/056-spuready/
---

# SPUREADY: start a movie sound stream

Starts a long sound that a scene follows, and resets its frame counter.

| | |
|---|---|
| **Opcode** | `0x056` |
| **Category** | Movies |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues on the next frame |
| **Used by the game** | 3 times in 3 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Stream** | Number of the sound stream | always `0` |

## Description

[SPUSYNC](../164-spusync/) then waits for given moments of the sound. The game uses it for the scene of Squall and Rinoa in the Ragnarok (`rgcock3`).

## Example

From `rgcock3`:

```
PSHN_L 0  # Stream
SPUREADY
```

## See also

[SPUSYNC](../164-spusync/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_SPUREADY` | 0x51F520 | Opcode handler |
