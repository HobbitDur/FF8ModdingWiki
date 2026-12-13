---
layout: default
title: Field script entity structure
parent: Field
permalink: /technical-reference/field/entity-struct/
---

1. TOC
{:toc}

# Field script entity structure

The in-memory structure behind every field actor — the script-VM state plus (for characters) the model/position/movement data. This is what the field script opcodes (`a1` = the entity) and the field runtime read and write. Addresses for FF8_EN.exe, image base 0x400000.

## Two-level layout

`FieldEntityHeader` (389 bytes) is a **shared script-VM header** nested at offset 0 of four entity kinds; the field VM (`field_script_vm_run_frame` / `fieldScriptCall`) iterates all four through their `entityHeader`:

| Entity type | Size | Used for |
|-------------|------|----------|
| `FieldSpecialEntity` | 436 | animated parts of the background |
| `FielObjectEntity` | 396 | doors |
| `FieldCharacterEntity416` | 416 | trigger lines |
| `FieldCharacterEntity612` | 612 | characters and everything else with a 3D model |

The model/position/movement/walkmesh region is **specific to the 612-byte character entity** — it is not part of the shared header (extending the header would corrupt the smaller layouts).

## Script header (`FieldEntityHeader`, 0x000–0x184)

Each entity runs up to **8 concurrent script threads by priority** (7 = highest, 0 = main script). The header holds the eval stack, the per-priority instruction pointers, and the current thread state.

| Offset | Type | Name | Meaning |
|--------|------|------|---------|
| 0x000 | u32[80] | `stack_data` | script argument / evaluation stack |
| 0x140 | u32[8] | `return_value`, `opcode_status`, `field_148`… | the eight temporary registers of the script ([PSHI_L]({{ site.baseurl }}/technical-reference/field/field-opcodes/008-pshi-l/)); register 0 receives the result of the opcodes |
| 0x160 | u32 | `execution_flags` | state flags, listed in the [opcode handler table]({{ site.baseurl }}/technical-reference/field/field-opcodes/handler-table/#entity-fields-used-by-the-handlers) |
| 0x164 | u16[8] | `script_ip_per_priority` | saved instruction pointer per priority slot |
| 0x174 | u8 | `ready_bit_index` | current priority level (0–7) |
| 0x175 | u8 | `opcode_ready_mask` | "first time" bit of each priority: set when the script reaches an instruction, cleared after its first call |
| 0x176 | u16 | `instructions_current_position` | current thread's script IP |
| 0x178 | u32 | `script_entrypoint_base` | base index into the field-script entry-point table (`base + event_id`) |
| 0x17C | u8[8] | `stack_base_per_priority` | stack base pointer per priority (on entry SP = base + 8) |
| 0x184 | u8 | `stack_current_position` | current stack pointer |

Opcodes that wait test `(1 << ready_bit_index) & opcode_ready_mask` to read their arguments only on the first call; `RET`/`RETTO` (`SCRIPT_RET`) writes 0xFFFF into `script_ip_per_priority[prio]` and restores the highest still-active priority into `instructions_current_position`.

## Character entity extras (`FieldCharacterEntity612`, 0x190–0x243)

Selected fields of the model/movement/walkmesh region (the header occupies 0x000–0x184):

| Offset | Type | Name | Meaning |
|--------|------|------|---------|
| 0x190 | s32×3 | `pos_x/y/z` | **live walkmesh position** (fixed-point ≫12), committed by `Field_Walkmesh_MoveEntityStep` |
| 0x188 | u8×2 | `gap_188[0..1]` | footstep sounds, indexes in the field's `.sfx`, -1 = default ([FOOTSTEP]({{ site.baseurl }}/technical-reference/field/field-opcodes/022-footstep/)) |
| 0x18A | u8×3 | `gap_188[2..4]` | model colour, 128 = normal |
| 0x19C | s32×3 | `pos_jump_start_x/y/z` | position saved at jump start |
| 0x1B4 | s32×3 | `move_pos_x/y/z` | target of the current MOVE, jump or climb |
| 0x1C0 | s32×3 | `move_target_x/y/z` | `move_pos` saved when a script interrupts a movement; RET restores it |
| 0x1D8 | u16×2 | `move_duration_frames` / `move_frame_counter` | MOVE/JUMP tween counters |
| 0x1DC | u16×2 | `turn_lerp_from/to` | TURN/DIR angle tween endpoints |
| 0x1E0/1E6/1EC | s16 | `model_offset_x/y/z` | draw offsets added to `pos ≫ 12` |
| 0x1F6 | u16 | `collision_radius` | collision and push radius (default 48 on load) |
| 0x1F8 | u16 | `gap_1f8` | talk radius (default 128) |
| 0x1FA | u16 | `current_triangle` | current walkmesh triangle index |
| 0x1FE/202 | u16 | `move_speed` / `move_speed_saved` | movement speed, 256 = 1 world unit per frame |
| 0x200 | u16 | `gap_200` | speed set by MSPEED, copied to `move_speed` by each move |
| 0x206–0x20C | u16 | `anim_frame_current/step/loop/count` | idle-animation frame stepping |
| 0x218 | s16 | `model_id` | model id |
| 0x21A/21C | u16 | `move_stop_distance` / `move_stop_distance_saved` | distance from the target at which a MOVE ends (direction, 1 = up, during a climb) |
| 0x21E | u16 | `motion_substate` | 0 = started, 1 = running, 2 = finished |
| 0x222–0x236 | s16 | `headlook_target_x/y/z`, pitch/yaw/frames | head-tracking block (`SetModelPoseAndHeadLook`) |
| 0x238/23A/23B | u8 | `headlook_max_pitch/max_yaw/active` | |
| 0x23C | u8 | `motion_state` | 0 = none, 1 = move, 2 = jump, 3 = ladder, 4 = ladder in three parts |
| 0x23F | u8 | `facing_angle` | movement/input facing (sin/cos source) |
| 0x240 | u8 | `keep_facing` | 1 = the model does not turn while moving (CMOVE) |
| 0x241 | u8 | `model_facing_angle` | rendered/tweened facing |
| 0x244 | u8 | `turn_lerp_mode` | 1 = constant speed, 2 = eased, 3 = finished |
| 0x249/24B/24C | u8 | `pushonoff` / `talkonoff` / `throughonoff` | collision/interaction toggles |
| 0x24E | u8 | `current_anim_id` | currently displayed base animation |
| 0x24F… | u8 | `baseanim1/2/3`, `ladderanim1-3` | idle / walk / run and ladder animation ids |
| 0x256 | u8 | `model_instance_idx` | index into `CHARA_MODEL_INSTANCE_TABLE` |
| 0x259 | u8×8 | `gap6[1..8]` | shadow radius in eight directions, in 4 world units |
| 0x261 | u8 | `gap6[9]` | shadow darkness (default 96) |
| 0x262 | u8 | `gap6[10]` | largest turn per frame while moving, 0 = no limit (MLIMIT) |

## Corrections to earlier notes

Mapping this struct corrected several offsets that had been guessed from partial reads:

* The **live walkmesh position is at 0x190** (400), not +484 — the +484 triple is `model_offset_x/y/z` (draw offsets). Position exists once.
* **Collision radius is at 0x1F6** (502), not +586 (which is a talk-event trigger request).
* The +436 triple is the **target** of the movement and +448 its saved copy, despite the names `move_pos` and `move_target` in IDA.
* The +538 word is the **stop distance** of a movement, not an angle.
* The +572 byte is a multi-value **`motion_state`** (0 to 4), not a boolean "moving" flag.

Addresses are for FF8_EN.exe (2000 PC release) as mapped in IDA (image base 0x400000).

## Function addresses

| Function | Address | Description |
|---|---|---|
| `SCRIPT_RET` | 0x51C5C0 | RET/RETTO opcode handler |
