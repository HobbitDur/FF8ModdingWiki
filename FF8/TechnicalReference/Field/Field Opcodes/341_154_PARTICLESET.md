---
layout: default
parent: Field Opcodes
title: 154_PARTICLESET
nav_order: 341
permalink: /technical-reference/field/field-opcodes/154-particleset/
---

# PARTICLESET: attach particles to this entity

Starts a particle emitter that follows this entity.

| | |
|---|---|
| **Opcode** | `0x154` |
| **Category** | Particles |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 22 times in 17 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Emitter** | Emitter of the .pmd file of the field, 0 to 15 | `0`, `1`, `3`, `8`, `13`, `14`, `15` |

## Example

From `fehall1`:

```
PSHN_L 1     # Emitter
PARTICLESET
```

## See also

[PARTICLEON](../14e-particleon/), [PARTICLEOFF](../14f-particleoff/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PARTICLESET` | 0x523140 | Opcode handler |
| `Field_FX_UpdateParticleEmitters` | 0x473DE0 | Creates the particles every frame |
| `FIELD_PMD_EMITTER_ACTIVE` | 0x1CE48F0 | State of the 16 emitters |
