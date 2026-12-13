---
layout: default
parent: Field Opcodes
title: 14F_PARTICLEOFF
nav_order: 336
permalink: /technical-reference/field/field-opcodes/14f-particleoff/
---

# PARTICLEOFF: stop particles

Stops a particle emitter of the field.

| | |
|---|---|
| **Opcode** | `0x14F` |
| **Category** | Particles |
| **Inline argument** | none |
| **Stack** | pops 1 |
| **Script flow** | Continues with the next instruction in the same frame |
| **Used by the game** | 195 times in 52 fields |

## Arguments

| Where | Name | Description | Values in the game scripts |
|---|---|---|---|
| Stack | **Emitter** | Emitter of the .pmd file of the field, 0 to 15 | `0` to `15`, mostly `0`, `1`, `2` |

## Example

From `bg2f_22`:

```
PSHN_L 1     # Emitter
PARTICLEOFF
```

## See also

[PARTICLEON](../14e-particleon/)

## PC implementation

| Function | Address | Role |
|---|---|---|
| `SCRIPT_PARTICLEOFF` | 0x523110 | Opcode handler |
| `Field_FX_UpdateParticleEmitters` | 0x473DE0 | Creates the particles every frame |
| `FIELD_PMD_EMITTER_ACTIVE` | 0x1CE48F0 | State of the 16 emitters |
