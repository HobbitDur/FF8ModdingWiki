---
layout: default
parent: Field Opcodes
title: 050_MOVIESYNC
nav_order: 81
permalink: /technical-reference/field/field-opcodes/050-moviesync/
---

# MOVIESYNC: wait for the movie

Waits until the current movie ends.

| | |
|---|---|
| **Opcode** | `0x050` |
| **Category** | Movies |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the movie ends |
| **Used by the game** | 184 times in 81 fields |

## Example

From `bg2f_11`:

```
MOVIESYNC
```

## Notes

-   Does not wait when movies are turned off ([MOVIECUT](../132-moviecut/)).

## See also

[MOVIE](../04f-movie/), [MOVIEREADY](../0a3-movieready/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MOVIESYNC` | 0x51F4F0 | Opcode handler |
