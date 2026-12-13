---
layout: default
parent: Field Opcodes
title: 01A_UNUSE
nav_order: 27
permalink: /technical-reference/field/field-opcodes/01a-unuse/
---

# UNUSE: remove this entity

Removes the entity from the field. It only works in the first script of the entity.

| | |
|---|---|
| **Opcode** | `0x01A` |
| **Category** | Entity setup |
| **Inline argument** | Unused |
| **Stack** | unchanged |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 2,670 times in 412 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Inline | **Unused** | Always 0 | always `0` |

## Description

It clears the "in use" flag of the entity. The engine reads that flag once, when the field has loaded and the first script of every entity has run: entities without it are removed from the list. They have no model, no scripts and no collision until the player leaves the field.

This is how scripts leave out characters who are not there at this point of the story.

## Example

From `bccent1a`:

```
UNUSE 0  # Unused
```

## Notes

-   Calling it later has no effect. Use [HIDE](../061-hide/) to hide an entity during a scene.
-   Script requests sent to a removed entity do nothing, so other scripts do not need to check.

## See also

[USE](../0e5-use/), [HIDE](../061-hide/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_UNUSE` | 0x51DD80 | Opcode handler |
| `jumpFromWorldmapToField` | 0x52BC00 | Loads the field scripts and drops the unused entities |
