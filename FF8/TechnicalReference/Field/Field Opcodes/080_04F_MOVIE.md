---
layout: default
parent: Field Opcodes
title: 04F_MOVIE
nav_order: 80
permalink: /technical-reference/field/field-opcodes/04f-movie/
---

# MOVIE: play movie

Starts the movie prepared by [MOVIEREADY](../0a3-movieready/).

| | |
|---|---|
| **Opcode** | `0x04F` |
| **Category** | Movies |
| **Inline argument** | none |
| **Stack** | unchanged |
| **Script flow** | Waits until the movie is ready, then continues |
| **Used by the game** | 138 times in 75 fields |

## Description

The script does not wait for the end: use [MOVIESYNC](../050-moviesync/). The opcode also doubles the movement and animation speed of every character, to make up for the lower frame rate of the movies.

## Example

From `bg2f_11`:

```
MOVIE
```

## Notes

-   Does nothing when movies are turned off ([MOVIECUT](../132-moviecut/)).

## See also

[MOVIEREADY](../0a3-movieready/), [MOVIESYNC](../050-moviesync/), [MOVIECUT](../132-moviecut/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_MOVIE` | 0x51F390 | Opcode handler |
| `start_movie` | 0x55A530 | Starts the movie |
