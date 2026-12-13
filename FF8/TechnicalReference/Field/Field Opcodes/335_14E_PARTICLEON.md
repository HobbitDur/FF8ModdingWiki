---
layout: default
parent: Field Opcodes
title: 14E_PARTICLEON
nav_order: 335
permalink: /technical-reference/field/field-opcodes/14e-particleon/
---

# PARTICLEON: start particles

Starts a particle emitter of the field: smoke, rain, sparks...

| | |
|---|---|
| **Opcode** | `0x14E` |
| **Category** | Particles |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 809 times in 113 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Emitter** | Emitter of the .pmd file of the field, 0 to 15 | `0` to `30`, mostly `0`, `1`, `2` |

## Example

From `bccent1a`:

```
PSHN_L 1    # Emitter
PARTICLEON
```

## See also

[PARTICLEOFF](../14f-particleoff/), [PARTICLESET](../154-particleset/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PARTICLEON` | 0x5230E0 | Opcode handler |
| `Field_FX_UpdateParticleEmitters` | 0x473DE0 | Creates the particles every frame |
| `FIELD_PMD_EMITTER_ACTIVE` | 0x1CE48F0 | State of the 16 emitters |
