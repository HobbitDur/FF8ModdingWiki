---
title: Animation sequences
layout: default
parent: Model file sections
permalink: /technical-reference/battle/model-sections/animation-sequences/
nav_order: 5
author: HobbitDur
---

1. TOC
{:toc}

## Animation sequences

An animation only moves the bones of a model. A **sequence** is the small script around it: it chooses which animation to
play and when, moves the model toward its target, plays the sounds, spawns the hit effects and applies the damage.
Every entity in battle is always running one: standing still is a sequence too.

A sequence is a list of **opcodes** (one byte each), most of them followed by parameters. This is the idle sequence of
nearly every monster:

| Bytes   | Meaning                                                     |
|---------|-------------------------------------------------------------|
| `A3`    | This sequence is the one to come back to                    |
| `00`    | Play animation 0 and wait for its end                       |
| `E6 FF` | Jump 1 byte back, to the `00`: the animation plays for ever |

### File layout

| Offset | Length                 | Description                                                                              |
|--------|------------------------|------------------------------------------------------------------------------------------|
| 0      | 2 bytes                | Number of sequences                                                                      |
| 2      | nbSequences \* 2 bytes | Position of each sequence, from the start of the section. 0 = the model does not have it |
| ...    |                        | The bytes of the sequences                                                               |

Sequence ids start at **1**: the position of sequence N is the N-th one. All `int16` values are little-endian.

A character's sequences are in its weapon file, see [character and weapon files](../../character-weapon-files/).

## How a sequence runs

Battles run at 15 frames per second. On each frame, for each entity, the game:

1. runs the [background sequence](#sequence-flow) from its first byte, if `9A` set one;
2. moves the current animation on by one frame;
3. goes on with the main sequence from where it stopped, until an opcode **pauses** it.

What pauses a sequence:

| Opcode        | The next opcode runs       |
|---------------|----------------------------|
| `00` - `7F`   | when the animation is over |
| `A1`, `A9`    | on the next frame          |
| `B9 <frames>` | `frames` later             |

Everything between two pauses happens on the same frame.

**At the start of the battle** every entity plays **sequence 8**, its entrance.

**Base sequence.** Each entity has a sequence to come back to when nothing else is queued, its idle: 1 at the start of
the battle. `A3` or `E5 0x0B` changes it. When a sequence ends (`A2`) with nothing queued, a monster goes back to its base
sequence, and a character plays the one that fits its
[status]({{site.baseurl}}/technical-reference/list/battle-animation-state/#default-sequence-ids): dead, weakened, defending...

The base sequence, the one being played and the one asked by the action are three different values. The
[monster opening camera](../../battle-cameras/#the-hardcoded-monster-choice-camera-0-or-1) compares the first and the last.

[Camera sequences](../camera-sequence/) use the same interpreter and the same calculations, with their own opcodes below C0
and their own variables.

## List of the opcodes

Each opcode has its own subsection, with what it does and an example.

**How to read them:** `<name>` is one byte, `<name:2>` is two bytes (`int16`), and `[name]` is one byte that is only there when a flag asks for it.

### By section

| Section                                                | Opcodes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Animations](#animations)                              | [`00` - `7F`](#op-00) [`A0`](#op-a0) [`A4`](#op-a4) [`BA`](#op-ba)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| [Sequence flow](#sequence-flow)                        | [`A1`](#op-a1) [`B9`](#op-b9) [`A2`](#op-a2) [`A3`](#op-a3) [`A7`](#op-a7) [`A9`](#op-a9) [`AC`](#op-ac) [`9A`](#op-9a)                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| [Look of the model](#look-of-the-model)                | [`80`](#op-80) [`81`](#op-81) [`85`](#op-85) [`86`](#op-86) [`94`](#op-94) [`9C`](#op-9c) [`BD`](#op-bd) [`9B`](#op-9b) [`BE`](#op-be) [`9F`](#op-9f) [`A6`](#op-a6) [`A8`](#op-a8)                                                                                                                                                                                                                                                                                                                                                                                        |
| [Moving](#moving)                                      | [`9E`](#op-9e) [`95`](#op-95) [`AD`](#op-ad) [`AE`](#op-ae)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| [Hits and targets](#hits-and-targets)                  | [`92`](#op-92) [`B4`](#op-b4) [`B0`](#op-b0) [`BF`](#op-bf) [`AA`](#op-aa) [`B2`](#op-b2) [`B7`](#op-b7) [`AF`](#op-af) [`93`](#op-93)                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| [Stage, camera and effects](#stage-camera-and-effects) | [`A5`](#op-a5) [`84`](#op-84) [`83`](#op-83) [`96`](#op-96) [`99`](#op-99) [`B1`](#op-b1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| [Sounds and texts](#sounds-and-texts)                  | [`B5`](#op-b5) [`B6`](#op-b6) [`B8`](#op-b8) [`97`](#op-97) [`98`](#op-98) [`BB`](#op-bb) [`91`](#op-91)                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| [Other opcodes](#other-opcodes)                        | [`AB`](#op-ab) [`9D`](#op-9d) [`82`](#op-82) [`BC`](#op-nothing) [`87` - `8F`](#op-nothing) [`B3`](#op-nothing)                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| [Calculations](#calculations)                          | [`C0`](#op-c0) [`C1`](#op-c0) [`C2`](#op-c0) [`C3`](#op-c0) [`C4`](#op-c4) [`C5`](#op-c4) [`C6`](#op-c4) [`C7`](#op-c4) [`C8`](#op-c8) [`C9`](#op-c8) [`CA`](#op-c8) [`CB`](#op-c8) [`CC`](#op-cc) [`CD`](#op-cc) [`CE`](#op-cc) [`CF`](#op-cc) [`D0`](#op-d0) [`D1`](#op-d0) [`D2`](#op-d0) [`D3`](#op-d0) [`D4`](#op-d4) [`D5`](#op-d4) [`D6`](#op-d4) [`D7`](#op-d4) [`D8`](#op-d8) [`D9`](#op-d8) [`DA`](#op-d8) [`DB`](#op-d8) [`DC`](#op-dc) [`DD`](#op-dc) [`DE`](#op-dc) [`DF`](#op-dc) [`E0`](#op-e0) [`E1`](#op-e0) [`E2`](#op-e0) [`E3`](#op-e0) [`E4`](#op-e4) |
| [Jumps](#jumps)                                        | [`E6`](#op-e6) [`ED`](#op-e6) [`E7`](#op-e7) [`EE`](#op-e7) [`E8`](#op-e8) [`EF`](#op-e8) [`E9`](#op-e9) [`F0`](#op-e9) [`EA`](#op-ea) [`F1`](#op-ea) [`EB`](#op-eb) [`F2`](#op-eb) [`EC`](#op-ec) [`F3`](#op-ec)                                                                                                                                                                                                                                                                                                                                                          |
| [Variables](#variables)                                | [`E5`](#op-e5)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| [Multi-part monsters](#multi-part-monsters-opcode-90)  | [`90`](#op-90)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

### By number

| Opcode                     | What for                                  | Section                                                |
|----------------------------|-------------------------------------------|--------------------------------------------------------|
| [`00` - `7F`](#op-00)      | Play an animation and wait                | [Animations](#animations)                              |
| [`80`](#op-80)             | Move a dynamic texture on                 | [Look of the model](#look-of-the-model)                |
| [`81`](#op-81)             | Fade out a model part                     | [Look of the model](#look-of-the-model)                |
| [`82`](#op-82)             | Share more statuses with the linked parts | [Other opcodes](#other-opcodes)                        |
| [`83`](#op-83)             | Command for the battle stage              | [Stage, camera and effects](#stage-camera-and-effects) |
| [`84`](#op-84)             | Stage from black                          | [Stage, camera and effects](#stage-camera-and-effects) |
| [`85`](#op-85)             | Show the selection cursor again           | [Look of the model](#look-of-the-model)                |
| [`86`](#op-86)             | Hide the selection cursor                 | [Look of the model](#look-of-the-model)                |
| [`87` - `8F`](#op-nothing) | Nothing                                   | [Other opcodes](#other-opcodes)                        |
| [`90`](#op-90)             | Link two entities                         | [Multi-part monsters](#multi-part-monsters-opcode-90)  |
| [`91`](#op-91)             | Print a text of the monster               | [Sounds and texts](#sounds-and-texts)                  |
| [`92`](#op-92)             | Prepare the attack                        | [Hits and targets](#hits-and-targets)                  |
| [`93`](#op-93)             | Start a sequence on another entity        | [Hits and targets](#hits-and-targets)                  |
| [`94`](#op-94)             | Shadow off or on                          | [Look of the model](#look-of-the-model)                |
| [`95`](#op-95)             | Back to the original position             | [Moving](#moving)                                      |
| [`96`](#op-96)             | Shake the camera                          | [Stage, camera and effects](#stage-camera-and-effects) |
| [`97`](#op-97)             | Sound of the entity, or miss              | [Sounds and texts](#sounds-and-texts)                  |
| [`98`](#op-98)             | General sound, or miss                    | [Sounds and texts](#sounds-and-texts)                  |
| [`99`](#op-99)             | Footsteps                                 | [Stage, camera and effects](#stage-camera-and-effects) |
| [`9A`](#op-9a)             | Background sequence                       | [Sequence flow](#sequence-flow)                        |
| [`9B`](#op-9b)             | Show the sprite given by a variable       | [Look of the model](#look-of-the-model)                |
| [`9C`](#op-9c)             | Stay in profile to the camera             | [Look of the model](#look-of-the-model)                |
| [`9D`](#op-9d)             | Mark as dead                              | [Other opcodes](#other-opcodes)                        |
| [`9E`](#op-9e)             | Move to an entity                         | [Moving](#moving)                                      |
| [`9F`](#op-9f)             | Blink timeline                            | [Look of the model](#look-of-the-model)                |
| [`A0`](#op-a0)             | Play an animation without waiting         | [Animations](#animations)                              |
| [`A1`](#op-a1)             | Stop for this frame                       | [Sequence flow](#sequence-flow)                        |
| [`A2`](#op-a2)             | End of the sequence                       | [Sequence flow](#sequence-flow)                        |
| [`A3`](#op-a3)             | Make this sequence the base one           | [Sequence flow](#sequence-flow)                        |
| [`A4`](#op-a4)             | Mark the animation as finished            | [Animations](#animations)                              |
| [`A5`](#op-a5)             | Light around the caster                   | [Stage, camera and effects](#stage-camera-and-effects) |
| [`A6`](#op-a6)             | Throw a model part away                   | [Look of the model](#look-of-the-model)                |
| [`A7`](#op-a7)             | Go to another sequence                    | [Sequence flow](#sequence-flow)                        |
| [`A8`](#op-a8)             | Fade the whole model                      | [Look of the model](#look-of-the-model)                |
| [`A9`](#op-a9)             | Stop for this frame, model recalculated   | [Sequence flow](#sequence-flow)                        |
| [`AA`](#op-aa)             | Apply the result to every target          | [Hits and targets](#hits-and-targets)                  |
| [`AB`](#op-ab)             | Renzokuken and gunblade triggers          | [Other opcodes](#other-opcodes)                        |
| [`AC`](#op-ac)             | Original model, then another sequence     | [Sequence flow](#sequence-flow)                        |
| [`AD`](#op-ad)             | Carry the target with one bone            | [Moving](#moving)                                      |
| [`AE`](#op-ae)             | Carry the target with two bones           | [Moving](#moving)                                      |
| [`AF`](#op-af)             | Start a sequence on the target            | [Hits and targets](#hits-and-targets)                  |
| [`B0`](#op-b0)             | Hit effect on itself                      | [Hits and targets](#hits-and-targets)                  |
| [`B1`](#op-b1)             | Footsteps, other sound                    | [Stage, camera and effects](#stage-camera-and-effects) |
| [`B2`](#op-b2)             | Apply the result, next target             | [Hits and targets](#hits-and-targets)                  |
| [`B3`](#op-nothing)        | Nothing                                   | [Other opcodes](#other-opcodes)                        |
| [`B4`](#op-b4)             | Hit effect on the target                  | [Hits and targets](#hits-and-targets)                  |
| [`B5`](#op-b5)             | Sound of the entity                       | [Sounds and texts](#sounds-and-texts)                  |
| [`B6`](#op-b6)             | Sound of the entity                       | [Sounds and texts](#sounds-and-texts)                  |
| [`B7`](#op-b7)             | Apply the result, same target             | [Hits and targets](#hits-and-targets)                  |
| [`B8`](#op-b8)             | General sound                             | [Sounds and texts](#sounds-and-texts)                  |
| [`B9`](#op-b9)             | Wait                                      | [Sequence flow](#sequence-flow)                        |
| [`BA`](#op-ba)             | Skip one frame of the animation           | [Animations](#animations)                              |
| [`BB`](#op-bb)             | Print the name of the attack              | [Sounds and texts](#sounds-and-texts)                  |
| [`BC`](#op-nothing)        | Nothing                                   | [Other opcodes](#other-opcodes)                        |
| [`BD`](#op-bd)             | Show a sprite of a dynamic texture        | [Look of the model](#look-of-the-model)                |
| [`BE`](#op-be)             | Eyes open, idle blink on or off           | [Look of the model](#look-of-the-model)                |
| [`BF`](#op-bf)             | Make the target flinch                    | [Hits and targets](#hits-and-targets)                  |
| [`C0`](#op-c0)             | Set the value                             | [Calculations](#calculations)                          |
| [`C1`](#op-c0)             | Set the value                             | [Calculations](#calculations)                          |
| [`C2`](#op-c0)             | Set the value                             | [Calculations](#calculations)                          |
| [`C3`](#op-c0)             | Set the value                             | [Calculations](#calculations)                          |
| [`C4`](#op-c4)             | Add                                       | [Calculations](#calculations)                          |
| [`C5`](#op-c4)             | Add                                       | [Calculations](#calculations)                          |
| [`C6`](#op-c4)             | Add                                       | [Calculations](#calculations)                          |
| [`C7`](#op-c4)             | Add                                       | [Calculations](#calculations)                          |
| [`C8`](#op-c8)             | Subtract                                  | [Calculations](#calculations)                          |
| [`C9`](#op-c8)             | Subtract                                  | [Calculations](#calculations)                          |
| [`CA`](#op-c8)             | Subtract                                  | [Calculations](#calculations)                          |
| [`CB`](#op-c8)             | Subtract                                  | [Calculations](#calculations)                          |
| [`CC`](#op-cc)             | Multiply                                  | [Calculations](#calculations)                          |
| [`CD`](#op-cc)             | Multiply                                  | [Calculations](#calculations)                          |
| [`CE`](#op-cc)             | Multiply                                  | [Calculations](#calculations)                          |
| [`CF`](#op-cc)             | Multiply                                  | [Calculations](#calculations)                          |
| [`D0`](#op-d0)             | Divide                                    | [Calculations](#calculations)                          |
| [`D1`](#op-d0)             | Divide                                    | [Calculations](#calculations)                          |
| [`D2`](#op-d0)             | Divide                                    | [Calculations](#calculations)                          |
| [`D3`](#op-d0)             | Divide                                    | [Calculations](#calculations)                          |
| [`D4`](#op-d4)             | Keep the common bits                      | [Calculations](#calculations)                          |
| [`D5`](#op-d4)             | Keep the common bits                      | [Calculations](#calculations)                          |
| [`D6`](#op-d4)             | Keep the common bits                      | [Calculations](#calculations)                          |
| [`D7`](#op-d4)             | Keep the common bits                      | [Calculations](#calculations)                          |
| [`D8`](#op-d8)             | Add bits                                  | [Calculations](#calculations)                          |
| [`D9`](#op-d8)             | Add bits                                  | [Calculations](#calculations)                          |
| [`DA`](#op-d8)             | Add bits                                  | [Calculations](#calculations)                          |
| [`DB`](#op-d8)             | Add bits                                  | [Calculations](#calculations)                          |
| [`DC`](#op-dc)             | Switch bits                               | [Calculations](#calculations)                          |
| [`DD`](#op-dc)             | Switch bits                               | [Calculations](#calculations)                          |
| [`DE`](#op-dc)             | Switch bits                               | [Calculations](#calculations)                          |
| [`DF`](#op-dc)             | Switch bits                               | [Calculations](#calculations)                          |
| [`E0`](#op-e0)             | Remainder of a division                   | [Calculations](#calculations)                          |
| [`E1`](#op-e0)             | Remainder of a division                   | [Calculations](#calculations)                          |
| [`E2`](#op-e0)             | Remainder of a division                   | [Calculations](#calculations)                          |
| [`E3`](#op-e0)             | Remainder of a division                   | [Calculations](#calculations)                          |
| [`E4`](#op-e4)             | Never use it                              | [Calculations](#calculations)                          |
| [`E5`](#op-e5)             | Write a variable                          | [Variables](#variables)                                |
| [`E6`](#op-e6)             | Jump always                               | [Jumps](#jumps)                                        |
| [`E7`](#op-e7)             | Jump if value > 0                         | [Jumps](#jumps)                                        |
| [`E8`](#op-e8)             | Jump if value >= 0                        | [Jumps](#jumps)                                        |
| [`E9`](#op-e9)             | Jump if value == 0                        | [Jumps](#jumps)                                        |
| [`EA`](#op-ea)             | Jump if value != 0                        | [Jumps](#jumps)                                        |
| [`EB`](#op-eb)             | Jump if value <= 0                        | [Jumps](#jumps)                                        |
| [`EC`](#op-ec)             | Jump if value < 0                         | [Jumps](#jumps)                                        |
| [`ED`](#op-e6)             | Jump always                               | [Jumps](#jumps)                                        |
| [`EE`](#op-e7)             | Jump if value > 0                         | [Jumps](#jumps)                                        |
| [`EF`](#op-e8)             | Jump if value >= 0                        | [Jumps](#jumps)                                        |
| [`F0`](#op-e9)             | Jump if value == 0                        | [Jumps](#jumps)                                        |
| [`F1`](#op-ea)             | Jump if value != 0                        | [Jumps](#jumps)                                        |
| [`F2`](#op-eb)             | Jump if value <= 0                        | [Jumps](#jumps)                                        |
| [`F3`](#op-ec)             | Jump if value < 0                         | [Jumps](#jumps)                                        |

The original game never uses `81`, `A4`, `B7`, `BC`, nor `CE`, `D2`, `D6`, `D7`, `DB`, `DE`, `DF`, `E0`, `E2`, `E3`, `E4`, nor the
jumps `EC` to `F3`.

## Animations

- [`00` to `7F`: play an animation and wait](#op-00)
- [`A0 <animation>`: play an animation without waiting](#op-a0)
- [`A4`: mark the animation as finished](#op-a4)
- [`BA`: skip one frame of the animation](#op-ba)

The flags are the [battle state controller flags]({{site.baseurl}}/technical-reference/list/battle-animation-state/#battle-state-controller-flags-some_flag). In the pictures, "hide" is `C1 FE E5 20`, which hides Raijin's staff. His animation 06 spins the staff above his head, and 03 is his fall.

### `00` to `7F`: play an animation and wait
{: #op-00 .no_toc }

Play this [animation](../model-animation/) and wait for its end: the next opcodes only run afterwards.

![06 then hide: Raijin spins his staff, which disappears after the animation. A0 06 then hide: his hands are empty during the whole animation]({{site.baseurl}}/assets/animseq/op_a0.jpg)

<video controls muted loop playsinline preload="none" width="776" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_a0.jpg" src="{{site.baseurl}}/assets/animseq/vid_a0.mp4"></video>

**Example** (GIM52A, sequence 11): `06`. Play animation 06 and wait for its end.

### `A0 <animation>`: play an animation without waiting
{: #op-a0 .no_toc }

Play an animation **without waiting**: the next opcodes run at once, so the sequence can move the model while it plays. It loops until another animation starts. If this animation is already playing it goes on undisturbed, unless it has just finished (flag 0x004).

| Parameter   | Meaning                 |
|-------------|-------------------------|
| `animation` | Number of the animation |

![06 then hide: Raijin spins his staff, which disappears after the animation. A0 06 then hide: his hands are empty during the whole animation]({{site.baseurl}}/assets/animseq/op_a0.jpg)

<video controls muted loop playsinline preload="none" width="776" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_a0.jpg" src="{{site.baseurl}}/assets/animseq/vid_a0.mp4"></video>

Second row: the opcodes after `A0 06` run at once, so the staff is already hidden while he spins it. With `06` alone (first row), they wait for the end of the animation.

**Example** (Abyss Worm, sequence 14): `A0 10` `B9 13`. Play animation 10, and go on 19 frames later while it plays.

### `A4`: mark the animation as finished
{: #op-a4 .no_toc }

Set the "animation finished" flag (0x004): the next `A0` restarts its animation even if it is already playing.

![A second A0 03 changes nothing while the animation plays; with A4 before it, the fall starts again]({{site.baseurl}}/assets/animseq/op_a4.jpg)

<video controls muted loop playsinline preload="none" width="736" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_a4.jpg" src="{{site.baseurl}}/assets/animseq/vid_a4.mp4"></video>

### `BA`: skip one frame of the animation
{: #op-ba .no_toc }

Move the current animation on by one more frame.

![With BA in the loop, the animation goes twice as fast]({{site.baseurl}}/assets/animseq/op_ba.jpg)

<video controls muted loop playsinline preload="none" width="736" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_ba.jpg" src="{{site.baseurl}}/assets/animseq/vid_ba.mp4"></video>

**Example** (Blobra, sequence 8): `BA`. In a loop: start the idle at a random frame, see [useful pieces](#useful-pieces).

## Sequence flow

- [`A1`: stop for this frame](#op-a1)
- [`B9 <frames>`: wait](#op-b9)
- [`A2`: end of the sequence](#op-a2)
- [`A3`: make this sequence the base one](#op-a3)
- [`A7 <sequence>`: go to another sequence](#op-a7)
- [`A9`: stop for this frame, model recalculated](#op-a9)
- [`AC <sequence>`: original model, then another sequence](#op-ac)
- [`9A <sequence>`: background sequence](#op-9a)

### `A1`: stop for this frame
{: #op-a1 .no_toc }

Stop for this frame, go on at the next opcode on the next one.

![The same loop, which turns Raijin 16 times by a little: with A1, one step per frame; with B9 04, one step every 4 frames]({{site.baseurl}}/assets/animseq/op_a1_b9.jpg)

<video controls muted loop playsinline preload="none" width="736" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_a1_b9.jpg" src="{{site.baseurl}}/assets/animseq/vid_a1_b9.mp4"></video>

**Example** (Squall, sequence 22): `A1` `C3 7F C5 FF E5 7F` `E7 F7`. The end of a loop that runs once per frame, see [useful pieces](#useful-pieces).

### `B9 <frames>`: wait
{: #op-b9 .no_toc }

The next opcode runs after this number of frames. `B9 01` is the same as `A1`; `B9 00` waits 256 frames.

| Parameter | Meaning                                   |
|-----------|-------------------------------------------|
| `frames`  | Number of frames, 15 per second. 00 = 256 |

![The same loop with A1, one step per frame, and with B9 04, one step every 4 frames]({{site.baseurl}}/assets/animseq/op_a1_b9.jpg)

<video controls muted loop playsinline preload="none" width="736" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_a1_b9.jpg" src="{{site.baseurl}}/assets/animseq/vid_a1_b9.mp4"></video>

**Example** (Abyss Worm, sequence 14): `B9 13`. Wait 19 frames (1.3 s).

### `A2`: end of the sequence
{: #op-a2 .no_toc }

Puts the rotation back to neutral, then starts the next sequence on the same frame: the queued one, else the base one.

![After A2: the queued sequence, else the base one]({{site.baseurl}}/assets/animseq/flow_a2.jpg)

**Example** (Squall, sequence 22): `95` `A2`. After covering an ally: back to his place, end.

### `A3`: make this sequence the base one
{: #op-a3 .no_toc }

This sequence becomes the base one. If another one is queued it starts at once, else the entity is marked as free: it can be interrupted (flag 0x040).

![A3: this sequence goes on, and each A2 comes back to it]({{site.baseurl}}/assets/animseq/flow_a3.jpg)

**Example** (GIM52A, sequence 1): `A3` `00` `E6 FF`. A whole idle: this is the base sequence, play animation 00 for ever.

### `A7 <sequence>`: go to another sequence
{: #op-a7 .no_toc }

Go to another sequence. There is no way back: it is a *goto*.

| Parameter  | Meaning                         |
|------------|---------------------------------|
| `sequence` | Number of the sequence to go to |

![A7 05: sequence 5 replaces this one]({{site.baseurl}}/assets/animseq/flow_a7.jpg)

**Example** (Mesmerize, sequence 12): `A7 02`. Go to sequence 2, its weakened idle.

### `A9`: stop for this frame, model recalculated
{: #op-a9 .no_toc }

Same as `A1`, but recalculates the model from its current pose first. The difference cannot be seen: `A1` holds the pose too.

**Example** (GIM52A, sequence 3): `A8 06` `A9` `E6 FF`. The end of nearly every death: disappear and leave the battle, holding the last pose for ever.

### `AC <sequence>`: original model, then another sequence
{: #op-ac .no_toc }

Put the original model back (after a model swap, weapon included) and the rotation to neutral, then start another sequence on the same frame.

| Parameter  | Meaning                                                                |
|------------|------------------------------------------------------------------------|
| `sequence` | Number of the sequence to start. 00 = the next one, as `A2` chooses it |

![AC 05: sequence 5, with the model and the direction reset]({{site.baseurl}}/assets/animseq/flow_ac.jpg)

**Example** (Squall, sequence 8): `AC 00`. In his entrance when the party strikes first (variable 0x22 = 1): original model, then the next sequence.

### `9A <sequence>`: background sequence
{: #op-9a .no_toc }

This sequence runs from its first byte on every frame, before the main one. It should only calculate (keep facing the target, animate a texture...) and end quickly, without playing an animation nor waiting. Skipped while combat flag 0x08 is set.

| Parameter  | Meaning                                                       |
|------------|---------------------------------------------------------------|
| `sequence` | Number of the sequence to run in the background. 00 = stop it |

![9A 53: sequence 83 turns Raijin on every frame while his own sequence plays an animation, until 9A 00]({{site.baseurl}}/assets/animseq/op_9a.jpg)

<video controls muted loop playsinline preload="none" width="420" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_9a.jpg" src="{{site.baseurl}}/assets/animseq/vid_9a.mp4"></video>

Sequence 83 (0x53) is only `C3 17 C4 60 00 E5 17 A1`: turn a little more.

**Example** (PuPu, sequence 8): `9A 0C`. From its entrance on, sequence 12 runs behind every other one: it moves its textures.

## Look of the model

- [`80 <texture>`: move a dynamic texture on](#op-80)
- [`81 <part>`: fade out a model part](#op-81)
- [`85`: show the selection cursor again](#op-85)
- [`86`: hide the selection cursor](#op-86)
- [`94`: shadow off or on](#op-94)
- [`9C`: stay in profile to the camera](#op-9c)
- [`BD <texture> <sprite>`: show a sprite of a dynamic texture](#op-bd)
- [`9B <texture> <variable>`: show the sprite given by a variable](#op-9b)
- [`BE <blink>`: eyes open, idle blink on or off](#op-be)
- [`9F <frame> <frame> .. FF`: blink timeline](#op-9f)
- [`A6 <part> <x:2> <y:2> <z:2> <spin:2>`: throw a model part away](#op-a6)
- [`A8 <mode>`: fade the whole model](#op-a8)

A model part is an object of the [model geometry](../model-geometry/). Parts are also shown and hidden one by one with
[variable 0x20](#showing-and-hiding-parts-e5-0x20).

### `80 <texture>`: move a dynamic texture on
{: #op-80 .no_toc }

Move a [dynamic texture](../dynamic-texture-data/) on by one step, at its own speed. If it has no other sprite, its area scrolls instead.

| Parameter | Meaning                       |
|-----------|-------------------------------|
| `texture` | Number of the dynamic texture |

![The lights under the UFO dim and come back in 9 frames]({{site.baseurl}}/assets/animseq/op_80.jpg)

<video controls muted loop playsinline preload="none" width="420" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_80.jpg" src="{{site.baseurl}}/assets/animseq/vid_80.mp4"></video>

The UFO runs `80 01` `80 02` on each frame, in its background sequence: the lights under it dim and come back.

**Example** (PuPu, sequence 4): `80 02`. In a loop, once per frame: dynamic texture 2 moves during 22 frames.

### `81 <part>`: fade out a model part
{: #op-81 .no_toc }

Fade out a model part in 15 frames. It then **stays hidden**, until `E5 0x20` shows it again.

| Parameter | Meaning                          |
|-----------|----------------------------------|
| `part`    | Number of the model part, from 0 |

![Opcode 81 on Raijin's staff: it glows, fades in one second and stays hidden]({{site.baseurl}}/assets/animseq/op_81.jpg)

<video controls muted loop playsinline preload="none" width="420" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_81.jpg" src="{{site.baseurl}}/assets/animseq/vid_81.mp4"></video>

### `85`: show the selection cursor again
{: #op-85 .no_toc }

Undoes `86`: the target cursor and the turn marker show again.

![The hand is hidden, then 85 shows it again]({{site.baseurl}}/assets/animseq/op_85.jpg)

<video controls muted loop playsinline preload="none" width="420" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_85.jpg" src="{{site.baseurl}}/assets/animseq/vid_85.mp4"></video>

**Example** (Ultimecia junctioned with Griever, c0m124, sequence 26): `85` `22` `A7 01`. Cursor shown again, play animation 22, then go to sequence 1.

### `86`: hide the selection cursor
{: #op-86 .no_toc }

Hides the target cursor and the turn marker on this entity. The model stays drawn. Only Ultimecia junctioned with Griever (c0m124) uses it, when she dies.

![Opcode 86: no more yellow triangle above Squall and no hand on his target]({{site.baseurl}}/assets/animseq/op_86.jpg)

### `94`: shadow off or on
{: #op-94 .no_toc }

Removes the shadow, or puts it back.

![Opcode 94 removes the shadow, a second 94 puts it back]({{site.baseurl}}/assets/animseq/op_94.jpg)

**Example** (NORG Pod, sequence 8): `94` `A8 01`. Entrance: no shadow, then appear.

### `9C`: stay in profile to the camera
{: #op-9c .no_toc }

Keep the model in profile to the camera, wherever the camera goes.

![With opcode 9C Raijin is seen from the side]({{site.baseurl}}/assets/animseq/op_9c.jpg)

**Example** (Cactuar, sequence 8): `9C`. First byte of its entrance. Only Cactuar uses it.

### `BD <texture> <sprite>`: show a sprite of a dynamic texture
{: #op-bd .no_toc }

Show one sprite of a dynamic texture.

| Parameter | Meaning                       |
|-----------|-------------------------------|
| `texture` | Number of the dynamic texture |
| `sprite`  | Number of the sprite to show  |

![Opcode BD: sprite 0, eyes open, and sprite 1, eyes closed]({{site.baseurl}}/assets/animseq/op_bd.jpg)

**Example** (Ultimecia, c0m121, sequence 13): `BE 00` `BD 00 00`. Stop blinking, eyes open while she attacks.

### `9B <texture> <variable>`: show the sprite given by a variable
{: #op-9b .no_toc }

Like `BD`, but the sprite number is read from a [variable](#variables).

| Parameter  | Meaning                                             |
|------------|-----------------------------------------------------|
| `texture`  | Number of the dynamic texture                       |
| `variable` | Number of the variable that holds the sprite number |

![9B 00 00 with 0 in variable 0: eyes open; with 1: eyes closed]({{site.baseurl}}/assets/animseq/op_9b.jpg)

**Example** (Right Orb, sequence 14): `9B 03 00`. Dynamic texture 3 shows the sprite whose number is in variable 0; the loop adds 1 to it on each frame.

### `BE <blink>`: eyes open, idle blink on or off
{: #op-be .no_toc }

Eyes open (sprite 0 of dynamic texture 0). The idle blink then closes them every 15 to 59 frames.

| Parameter | Meaning                                            |
|-----------|----------------------------------------------------|
| `blink`   | 00 = stop the idle blink. Anything else = start it |

![Eyes closed, then BE 01 opens them and starts the blinking]({{site.baseurl}}/assets/animseq/op_be.jpg)

<video controls muted loop playsinline preload="none" width="360" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_be.jpg" src="{{site.baseurl}}/assets/animseq/vid_be.mp4"></video>

**Example** (Squall, sequence 8): `A8 01` `BE 01`. In his entrance: appear, and start blinking.

### `9F <frame> <frame> .. FF`: blink timeline
{: #op-9f .no_toc }

The eyes start open, and each byte is the frame, counted from the start, at which they close or open again. When the sequence changes, eyes open and idle blink on.

| Parameter | Meaning                                                                |
|-----------|------------------------------------------------------------------------|
| `frame`   | Frames at which the eyes close, open, close... counted from the opcode |
| FF        | End of the list                                                        |

![9F 14 28 3C 50 FF on Raijin: eyes open from frame 40, closed from frame 60, open from frame 80]({{site.baseurl}}/assets/animseq/op_9f.jpg)

<video controls muted loop playsinline preload="none" width="360" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_9f.jpg" src="{{site.baseurl}}/assets/animseq/vid_9f.mp4"></video>

`9F 14 28 3C 50 FF`: the eyes close at frames 20 and 60, and open at frames 40 and 80.

**Example** (Squall, sequence 11): `9F 14 1B FF`. He casts a spell with his eyes closed from frame 20 to frame 27.

### `A6 <part> <x:2> <y:2> <z:2> <spin:2>`: throw a model part away
{: #op-a6 .no_toc }

The part leaves the model where its bone is and flies for 15 frames: it loses 1/8 of its speed per frame,
and gravity adds 100 to Y. It fades meanwhile and **stays hidden** afterwards, like with `81`. Only Mesmerize and Red Giant
lose a part this way.

| Parameter | Meaning                                          |
|-----------|--------------------------------------------------|
| `part`    | Number of the model part, from 0                 |
| `x:2`     | Speed on X                                       |
| `y:2`     | Speed on Y, negative = up                        |
| `z:2`     | Speed on Z                                       |
| `spin:2`  | Rotation added on each frame, 4096 = a full turn |

![Opcode A6 on Raijin's staff: thrown up, then hidden for good]({{site.baseurl}}/assets/animseq/op_a6.jpg)

<video controls muted loop playsinline preload="none" width="480" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_a6.jpg" src="{{site.baseurl}}/assets/animseq/vid_a6.mp4"></video>

**Example** (Mesmerize, sequence 12): `A6 07` `00 00 E0 FC` `F4 01 00 FD`. Throw part 7 away: speed 0, -800, 500, rotation -768 per frame.

### `A8 <mode>`: fade the whole model
{: #op-a8 .no_toc }

| `mode` | Effect                                                                               | Used by the original game                                  |
|--------|--------------------------------------------------------------------------------------|------------------------------------------------------------|
| `01`   | Appear: from invisible to normal. Does not bring back a model hidden by `03` or `04` | 217 times, nearly all in the entrances (sequence 8)        |
| `02`   | Appear again after `03` or `04`                                                      | 49 times                                                   |
| `03`   | Disappear and stay invisible                                                         | 75 times                                                   |
| `04`   | Turn red, then disappear                                                             | no                                                         |
| `05`   | Leave the battle at once                                                             | once (Tonberry)                                            |
| `06`   | Disappear, then leave the battle                                                     | 149 times, nearly all in the deaths (sequence 3)           |
| `07`   | `04`, then leave the battle                                                          | no                                                         |
| `08`   | White flicker, not visible on PC when the model is already at full brightness        | no                                                         |
| `09`   | Step back, then hop to its place after 15 frames                                     | by the game itself, on a [covered ally](#covering-an-ally) |
| `0C`   | Appear again at an even pace                                                         | twice (sorceresses)                                        |
| `0D`   | Disappear at an even pace, then leave the battle                                     | 4 times (Propagators' deaths)                              |

An invincible entity gets the even-paced version of `01` and `03` by itself (`0A` and `0B`).

![A8 04: Raijin turns red then disappears. A8 0A: he appears at an even pace]({{site.baseurl}}/assets/animseq/op_a8_fades.jpg)

![A8 01, A8 03 and A8 02 on Raijin over one second]({{site.baseurl}}/assets/animseq/op_a8.jpg)

<video controls muted loop playsinline preload="none" width="864" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_a8.jpg" src="{{site.baseurl}}/assets/animseq/vid_a8.mp4"></video>

**Example** (GIM52A, sequence 8): `A8 01`. Appear, in its entrance.

## Moving

- [`9E <slot> <frames>`: move to an entity](#op-9e)
- [`95`: back to the original position](#op-95)
- [`AD <bone> <place:2> <frames>`: carry the target with one bone](#op-ad)
- [`AE <bone 1> <bone 2> <place:2> <frames>`: carry the target with two bones](#op-ae)

A model has two positions that add up: the **position of the entity** on the stage, moved by `9E`, `95` and `E5 0x2C`, and an
**offset** of the model around it, set by [variables 0x0D to 0x0F](#moving-the-model-0x0d-to-0x0f). Attack runs use the offset.

Most moves use the variables: see [moving the model](#moving-the-model-0x0d-to-0x0f), [turning](#turning-0x17) and [Tonberry's walk](#walking-on-the-stage-0x2c).

### `9E <slot> <frames>`: move to an entity
{: #op-9e .no_toc }

Move to the place of another entity. That place becomes the original one: `95` does not bring the entity back.

| Parameter | Meaning                                                            |
|-----------|--------------------------------------------------------------------|
| `slot`    | Slot of the entity to go to: 0 to 2 = party, 3 and more = monsters |
| `frames`  | Number of frames of the move                                       |

![Opcode 9E with 0A and 1E: Raijin reaches Quistis in 0.7 or 2 seconds]({{site.baseurl}}/assets/animseq/op_9e.jpg)

<video controls muted loop playsinline preload="none" width="568" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_9e.jpg" src="{{site.baseurl}}/assets/animseq/vid_9e.mp4"></video>

**Example** (Granaldo, sequence 13): `9E 04 18`. Go to slot 4, a Raldo, in 24 frames.

### `95`: back to the original position
{: #op-95 .no_toc }

Back to the original position (X and Z).

![Zell is in front of Squall; 95 brings him back to his place]({{site.baseurl}}/assets/animseq/op_95.jpg)

<video controls muted loop playsinline preload="none" width="480" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_95.jpg" src="{{site.baseurl}}/assets/animseq/vid_95.mp4"></video>

**Example** (Squall, sequence 22): `95` `A2`. Every character ends the sequence that covers an ally with it.

### `AD <bone> <place:2> <frames>`: carry the target with one bone
{: #op-ad .no_toc }

The same as `AE` with only one bone.

| Parameter | Meaning                                                |
|-----------|--------------------------------------------------------|
| `bone`    | Bone that holds the target. FF: the target's own place |
| `place:2` | Place along the bone, 0 (joint) to 4096 (tip)          |
| `frames`  | Number of frames                                       |

![Opcode AD: Quistis held by Raijin for 45 frames, then back to her place]({{site.baseurl}}/assets/animseq/op_ad.jpg)

<video controls muted loop playsinline preload="none" width="600" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_ad.jpg" src="{{site.baseurl}}/assets/animseq/vid_ad.mp4"></video>

**Example** (Death Claw, sequence 15): `AD 2B 00 00 1A`. The target sticks to bone 43 for 26 frames.

### `AE <bone 1> <bone 2> <place:2> <frames>`: carry the target with two bones
{: #op-ae .no_toc }

The current target sticks to a bone of this entity, or midway between two bones (two claws, two jaws). When the time is over, it is back at its own place. Its shadow is hidden meanwhile.

| Parameter | Meaning                                                                          |
|-----------|----------------------------------------------------------------------------------|
| `bone 1`  | Bone. FF: the target's own place. + 0x80: held by its base instead of its centre |
| `bone 2`  | Second bone. FF: one bone only                                                   |
| `place:2` | Place along the bone, 0 (joint) to 4096 (tip)                                    |
| `frames`  | Number of frames                                                                 |

![Opcode AE: Quistis held between two bones of Raijin, then back to her place]({{site.baseurl}}/assets/animseq/op_ae.jpg)

<video controls muted loop playsinline preload="none" width="600" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_ae.jpg" src="{{site.baseurl}}/assets/animseq/vid_ae.mp4"></video>

**Example** (Wendigo, sequence 14): `AE 14 13 00 08 25`. The target is held between bones 20 and 19, at half their length, for 37 frames.

## Hits and targets

- [`92 <target>`: prepare the attack](#op-92)
- [`B4 <effect> <flags> ...`: hit effect on the target](#op-b4)
- [`B0 <effect> <flags> ...`: hit effect on itself](#op-b0)
- [`BF <sequence>`: make the target flinch](#op-bf)
- [`AA`: apply the result to every target](#op-aa)
- [`B2`: apply the result, next target](#op-b2)
- [`B7`: apply the result, same target](#op-b7)
- [`AF <sequence>`: start a sequence on the target](#op-af)
- [`93 <who> <sequence>`: start a sequence on another entity](#op-93)
- [Covering an ally](#covering-an-ally)
- [Flags of the hit effects (`B0` and `B4`)](#hit-effects-b0-and-b4)

The game has already computed the attack when the sequence starts: who is hit, for how much, with which status. The sequence
only chooses **when** each thing shows. When an attack launches a magic, the effect applies the results itself: the sequence
must not use `AA`.

**Two "current targets".** `B2` moves the one used by `B4`, `B7`, `BF`'s check and variable 0x19. `BF`, `AD`, `AE` and `AF` act on
the entity of variable 0x18, which only `92` changes. To hit several targets one after the other: `B4 .. B2 .. B4 .. B7`, without
`AA`, and check the number of targets first (variable 0x29).

### `92 <target>`: prepare the attack
{: #op-92 .no_toc }

Measures the distance to the target (variables 0x10 and 0x11) and its direction (0x1A), and turns the attacker to face it. With several targets, their centre is used.

| Parameter | Meaning                                                                                 |
|-----------|-----------------------------------------------------------------------------------------|
| `target`  | 00 to 06: slot of the target. 07 and more, usually `FF`: keep the targets of the action |

- **00 to 06:** this slot becomes the target. The attacker stays the one of the current action.
- **07 and more:** this entity becomes the attacker and keeps the targets of the action. Use it in a sequence started by `93` or `AF`.

![92 00 turns Raijin toward slot 0, 92 01 toward slot 1]({{site.baseurl}}/assets/animseq/op_92.jpg)

<video controls muted loop playsinline preload="none" width="320" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_92.jpg" src="{{site.baseurl}}/assets/animseq/vid_92.mp4"></video>

**Example** (Lefty, sequence 17): `92 FF`. Started by Vysage: Lefty becomes the attacker.

### `B4 <effect> <flags> ...`: hit effect on the target
{: #op-b4 .no_toc }

Sparks, slash... The effect, then the [flags](#hit-effects-b0-and-b4). Skipped if the attack missed. Also starts the [cover](#covering-an-ally), if there is one.

| Parameter | Meaning                                                                           |
|-----------|-----------------------------------------------------------------------------------|
| `effect`  | Number of the effect                                                              |
| `flags`   | Where it appears, and which bytes follow: see [the flags](#hit-effects-b0-and-b4) |

![The same place with B4 1A 00 and with B4 19 00: two different effects on Quistis]({{site.baseurl}}/assets/animseq/op_b4.jpg)

<video controls muted loop playsinline preload="none" width="696" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_b4.jpg" src="{{site.baseurl}}/assets/animseq/vid_b4.mp4"></video>

**Example** (GIM52A, sequence 14): `B4 19 00`. Effect 19 on the hit bone of the target.

### `B0 <effect> <flags> ...`: hit effect on itself
{: #op-b0 .no_toc }

The same on the entity itself. Always shown, even on a miss.

| Parameter | Meaning                                                                           |
|-----------|-----------------------------------------------------------------------------------|
| `effect`  | Number of the effect                                                              |
| `flags`   | Where it appears, and which bytes follow: see [the flags](#hit-effects-b0-and-b4) |

![The same effect with flags 00, 08, 28 and 40: hit bone, staff, ground under the staff, free place]({{site.baseurl}}/assets/animseq/op_b0_flags.jpg)

**Example** (Mesmerize, sequence 13): `B0 03 28 1B`. Effect 3 on the ground under its bone 27.

### `BF <sequence>`: make the target flinch
{: #op-bf .no_toc }

The target plays one of its own sequences. Only the movement: no damage, no effect.

| Parameter  | Meaning                                                                                     |
|------------|---------------------------------------------------------------------------------------------|
| `sequence` | Number of the sequence that the target plays, in **its own** file. `04` is the hit reaction |

![The same attack with BF 04, BF 06 and BF 09: Squall plays his sequence 4, 6 or 9]({{site.baseurl}}/assets/animseq/op_bf.jpg)

<video controls muted loop playsinline preload="none" width="864" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_bf.jpg" src="{{site.baseurl}}/assets/animseq/vid_bf.mp4"></video>

Only the parameter changes between the three: Squall plays his own sequence 4, 6 or 9. The original attacks always use `04`, on the same frame as the hit effect (`B4`).

**It does nothing** outside an attack, if the attack missed, if the target defends or is invincible, if it covers an ally, or if it is busy.

**Example** (Bite Bug, sequence 12): `BF 04`. See its [attack](#example-the-attack-of-the-bite-bug).

### `AA`: apply the result to every target
{: #op-aa .no_toc }

All at once: numbers, statuses, death, counter-attack.

![AA: the damage of the bite shows]({{site.baseurl}}/assets/animseq/op_aa.jpg)

**Example** (GIM52A, sequence 14): `AA`. Apply the damage, right after the hit effect.

### `B2`: apply the result, next target
{: #op-b2 .no_toc }

Apply the result to the current target, then go to the **next target**.

![The HP after each B2: Quistis is hit first, Squall 20 frames later]({{site.baseurl}}/assets/animseq/op_b2.jpg)

This is a test: Sand Shake of the Abyss Worm with `B9 14` added after each `B2`. The five original attacks that use `B2` have no pause in their loop: everybody is hit on the same frame.

**Example** (Abyss Worm, sequence 14): `B4 18 00` `B2`. In a loop, once per target (variable 0x29): effect 18 and damage, then the next target.

### `B7`: apply the result, same target
{: #op-b7 .no_toc }

Apply the result to the current target, without going to the next one.

![HP during B7, B2, B7: Quistis is hit twice, then Squall]({{site.baseurl}}/assets/animseq/op_b7.jpg)

**Trap: applying the result twice to the same target doubles its damage.** Here `B7` then `B2` both hit Quistis. The HP on screen drop twice (33) while the real HP drop only once (267). When the action ends, the game copies the HP on screen into the real HP: the second hit really counts. Tested on party members.

### `AF <sequence>`: start a sequence on the target
{: #op-af .no_toc }

The target starts one of its own sequences.

| Parameter  | Meaning                                                           |
|------------|-------------------------------------------------------------------|
| `sequence` | Number of the sequence that the target plays, in **its own** file |

![AF 04: Quistis, the target, plays her sequence 4]({{site.baseurl}}/assets/animseq/op_af.jpg)

<video controls muted loop playsinline preload="none" width="600" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_af.jpg" src="{{site.baseurl}}/assets/animseq/vid_af.mp4"></video>

**Example** (X-ATM092, sequence 14): `AF 04`. The target plays its own sequence 4 (hit).

### `93 <who> <sequence>`: start a sequence on another entity
{: #op-93 .no_toc }

Another entity starts one of its own sequences.

| Parameter  | Meaning                                                                                    |
|------------|--------------------------------------------------------------------------------------------|
| `who`      | Who: 00 to 0F = the entity in this slot. 10 and more = every other entity with this com_id |
| `sequence` | Number of the sequence it plays, in its own file                                           |

![93 01 04: Squall, slot 1, plays his sequence 4]({{site.baseurl}}/assets/animseq/op_93.jpg)

<video controls muted loop playsinline preload="none" width="600" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_93.jpg" src="{{site.baseurl}}/assets/animseq/vid_93.mp4"></video>

**Example** (Vysage, sequence 14): `93 37 11` `93 38 11`. Start sequence 17 on Lefty (com_id 0x37) and on Righty (0x38).

### Covering an ally

When a party member takes the hit for another one (the *Cover* ability), `B4` or `BF` moves the target to the place of that ally and starts its
sequence 22, while the ally steps back. Sequence 22 ends with `95`, which brings the target back. The damage of a covered hit is halved.

![Cover: Zell goes in front of Squall, takes the hit, then goes back to his place]({{site.baseurl}}/assets/animseq/op_cover.jpg)

<video controls muted loop playsinline preload="none" width="480" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_cover.jpg" src="{{site.baseurl}}/assets/animseq/vid_cover.mp4"></video>

### Hit effects (B0 and B4)

`<effect> <flags>`, then the bytes that the flags ask for, in this order: `[angle] [size] [palette]`, then the place.

There are 42 effects, `00` to `29`. A higher number reads outside the table.

![The hit effects 00 to 22 and 26 to 29, each next to Raijin]({{site.baseurl}}/assets/animseq/hit_effects.jpg)

<video controls muted loop playsinline preload="none" width="1248" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_hit_effects.jpg" src="{{site.baseurl}}/assets/animseq/vid_hit_effects.mp4"></video>

**`0B` to `13` and `1D` are slashes and claws:** without an angle they are flat streaks, so give them one. Here with `A0`, the angle of the G-Soldier's sword (`B4 0B 01 A0`):

![Effects 0B to 13 and 1D turned by A0: one, two or three diagonal slashes]({{site.baseurl}}/assets/animseq/hit_slashes.jpg)

The G-Soldier's attack itself, at half speed. The slash goes the other way because the camera is on the other side: the game then mirrors the effect.

<video controls muted loop playsinline preload="none" width="640" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_hit_gsoldier.jpg" src="{{site.baseurl}}/assets/animseq/vid_hit_gsoldier.mp4"></video>

**Example** (G-Soldier, c0m071, sequence 12): `B4 0B 01 A0`. One yellow slash on the hit bone of the target, turned by A0 (225 degrees).

- **`22` to `25`: only for Rinoa.** She throws her Blaster Edge: it flies past the target in a loop, hits it, and comes back to her hand. They draw her weapon's model: on a monster, `B0 22` crashes the game. They also apply the result, like `B2`.
- `08` and `09` also show broken squares: their picture is not complete.
- `26` to `28` are small 3D models instead of flat pictures, and play the game's sound 114 (0x72).
- `01` is the same as `00`, `29` the same as `20`, and `21` is `05` in another colour.
- `00`, `04`, `06` to `0A`, `1F` and `23` to `29` are never used by the original game.

| Flag                   | Meaning                                                                                                                                                                                                              |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0x01                   | One more byte: `angle`. `00` to `FF` = a full turn, clockwise                                                                                                                                                        |
| 0x02                   | One more byte: `size`. `10` = normal (without this flag), `08` = half, `20` = double, `7F` at most. Its bit 7 is set by the game, to mirror the effect when the camera is on the other side                          |
| 0x04                   | One more byte: `palette`, the set of colours of the effect. 0x80 + the number of a palette: 26 exist, `80` to `99`. **Without the 0x80 it does nothing**: that is the case of the few original sequences that use it |
| 0x08                   | One more byte: the bone where it appears. **Warning**: when `B4` misses, this byte is not skipped and runs as the next opcode (tested: bone 05 plays animation 05). The original game avoids this case               |
| 0x10                   | On a random bone                                                                                                                                                                                                     |
| 0x20                   | On the ground, under the bone of 0x08 or 0x10                                                                                                                                                                        |
| 0x40                   | Three more `int16`: its place around the entity (x, y, z)                                                                                                                                                            |
| none of 0x08/0x10/0x40 | On the hit bone of the entity, the one of [variable 0x1D](#bones-of-the-effects-0x1d-and-0x1e)                                                                                                                       |

![Angle on effect 1D, size and palette on effect 18]({{site.baseurl}}/assets/animseq/hit_params.jpg)

The 26 palettes, from the file `A8DEF.TIM`. **Each row is one value of `palette`:** the picture of an effect is drawn with 16 shades, from its faint edges (left) to its bright centre (right), and the row gives the colour of each shade. `95` is all black: the effect does not show. `97` and `98` are the same.

![The 26 palettes of the hit effects, 80 to 99]({{site.baseurl}}/assets/animseq/hit_palettes.png)

An effect can use up to four palettes for its parts, and `palette` only replaces the first one: an effect made of several colours is only partly recoloured.

**Example** (Grendel, c0m053, sequence 13): `B4 1D 03 CA 0B`. Effect 1D on the hit bone of the target, turned by CA (284 degrees), at 0B / 10 of its size (two thirds).

## Stage, camera and effects

- [`A5 <kind>`: light around the caster](#op-a5)
- [`84 <frames>`: stage from black](#op-84)
- [`83 <command>`: command for the battle stage](#op-83)
- [`96 <start> <end> <frames>`: shake the camera](#op-96)
- [`99 <bone> <step> .. FF`: footsteps](#op-99)
- [`B1 <bone> <step> .. FF`: footsteps, other sound](#op-b1)

### `A5 <kind>`: light around the caster
{: #op-a5 .no_toc }

The light and the sound of an entity that casts. **It does not start the magic**: see [launching a magic](#launching-a-magic).

| `kind` | Light                                                                         | Sounds of the game |
|--------|-------------------------------------------------------------------------------|--------------------|
| `00`   | Magic of a character or a boss: blue stars, green flames                      | 5 and 6            |
| `01`   | GF: bubbles. Forced for the summons played like a spell (abilities 15 and 70) | 7 and 8            |
| `02`   | Limit break: golden beams                                                     | 22 and 23          |
| `03`   | Blue beams. Only Zell, before the end of his Duel (sequence 28)               | 22 and 23          |
| `04`   | Magic of a monster: green sparkles on its bones                               | 19 and 20          |
| `05`   | The same as `04`, twice as big. Never used by the original game               | 19 and 20          |

The size of `00` to `03` follows the radius of the caster's model.

![The six lights of A5, 00 to 05, on Raijin]({{site.baseurl}}/assets/animseq/op_a5_lights.jpg)

**Example** (GIM52A, sequence 11): `A5 04`. Sparkles while the monster casts.

#### Launching a magic

The sequence and the game wait for each other with two [state flags]({{site.baseurl}}/technical-reference/list/battle-animation-state/#battle-state-controller-flags-some) of variable 0x08:

1. The game sets flag 0x10 when the effect is loaded. The sequence waits for it in a loop.
2. The sequence sets flag 0x20, "fire", with `C3 08 D9 20 E5 08`: the game launches the effect, which applies the damage itself.

**Never remove this `D9 20` from the sequence of a magic attack:** the effect never starts and the battle stays blocked, nobody can act any more (tested).

### `84 <frames>`: stage from black
{: #op-84 .no_toc }

The battle stage turns black at once, then comes back little by little. The models stay lit.

| Parameter | Meaning                                  |
|-----------|------------------------------------------|
| `frames`  | Number of frames to come back from black |

![Opcode 84 with 0A and 1E: the stage is back after 0.7 or 2 seconds]({{site.baseurl}}/assets/animseq/op_84.jpg)

**Example** (Squall, sequence 25): `84 0A`. The stage comes back from black in 10 frames.

### `83 <command>`: command for the battle stage
{: #op-83 .no_toc }

The original game only uses `64` to `67`, in the final fight.

| `command` | Command                                                                        |
|-----------|--------------------------------------------------------------------------------|
| `00`      | Read the geometry of the stage                                                 |
| `01`      | Read its textures                                                              |
| `02`      | Start its camera and its tasks                                                 |
| `64`      | Stage 142: the clouds move 7 times faster and the picture shakes on each frame |
| `65`      | Stage 142: stop it                                                             |
| `66`      | Stage 142: the clouds move 50 times faster and the picture shakes harder       |
| `67`      | Stage 142: stop it                                                             |

<video controls muted loop playsinline preload="none" width="984" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_83.jpg" src="{{site.baseurl}}/assets/animseq/vid_83.mp4"></video>

Stage 142 is the one of the final fight. Two more things are in the code but do not show:

- `66` leaves a trail behind what moves. The original game copies the picture shown on the screen over the new one; FFNx copies the new one over itself.
- `64` changes the colours of the stage, by drawing over its palettes in the PlayStation video memory. The PC version cannot do it.

**Example** (Griever, c0m122, sequence 18): `83 64`. Start the fast clouds and the shake.

### `96 <start> <end> <frames>`: shake the camera
{: #op-96 .no_toc }

Shake the camera up and down, from one strength to another.

| Parameter | Meaning               |
|-----------|-----------------------|
| `start`   | Strength at the start |
| `end`     | Strength at the end   |
| `frames`  | Number of frames      |

![Opcode 96: the whole picture jumps up, then down two frames later; the red line stays in place]({{site.baseurl}}/assets/animseq/op_96.jpg)

<video controls muted loop playsinline preload="none" width="520" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_96.jpg" src="{{site.baseurl}}/assets/animseq/vid_96.mp4"></video>

The red line does not move: the picture jumps above and below it. With `96 00 C8 1E` the jumps grow from nothing to strength 200 in 30 frames.

**Example** (Ifrit, sequence 12): `96 64 00 05`. Shake the camera from strength 100 to 0 in 5 frames.

### `99 <bone> <step> .. FF`: footsteps
{: #op-99 .no_toc }

Footsteps: a puff of dust and a sound under a foot. One byte per step.

| Parameter | Meaning                                                                         |
|-----------|---------------------------------------------------------------------------------|
| `bone`    | Bone of the foot                                                                |
| `step`    | One byte per step: bits 0-5 = frames to wait, bit 6 = no dust, bit 7 = no sound |
| FF        | End of the list                                                                 |

![Opcode 99: a puff of dust under Raijin's foot]({{site.baseurl}}/assets/animseq/op_99_dust.jpg)

<video controls loop playsinline preload="none" width="440" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_99.jpg" src="{{site.baseurl}}/assets/animseq/vid_99.mp4"></video>

<audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_99.mp3"></audio>

**Example** (Base Leader, sequence 12): `99 15 21 FF`. One step of bone 21, 33 frames later: dust and sound.

### `B1 <bone> <step> .. FF`: footsteps, other sound
{: #op-b1 .no_toc }

The same as `99` with another sound, for the other foot.

| Parameter | Meaning                        |
|-----------|--------------------------------|
| `bone`    | Bone of the foot               |
| `step`    | One byte per step, as for `99` |
| FF        | End of the list                |

![Opcode B1: a puff of dust under Raijin's other foot]({{site.baseurl}}/assets/animseq/op_b1.jpg)

<video controls loop playsinline preload="none" width="440" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_b1.jpg" src="{{site.baseurl}}/assets/animseq/vid_b1.mp4"></video>

<audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b1.mp3"></audio>

**Example** (Base Leader, sequence 12): `B1 16 1F 23 FF`. Two steps of bone 22: after 31 frames, then 35 frames later.

## Sounds and texts

- [`B5 <sound> <flags> [channel]`: sound of the entity](#op-b5)
- [`B6 <sound> <flags> [channel]`: sound of the entity](#op-b6)
- [`B8 <sound> <flags> [channel]`: general sound](#op-b8)
- [`97 <sound> <flags> [channel]`: sound of the entity, or miss](#op-97)
- [`98 <sound> <flags> [channel]`: general sound, or miss](#op-98)
- [`BB`: print the name of the attack](#op-bb)
- [`91 <text> <frames>`: print a text of the monster](#op-91)

The sounds were recorded in the game, without the music. The second byte is made of flags. The sound comes from the side of the screen where its source
is: use headphones to hear it.

| Flag | Meaning                                                 |
|------|---------------------------------------------------------|
| 0x01 | The source is the target. Without it, the entity itself |
| 0x04 | Centred, no source                                      |
| 0x02 | One more byte: the [sound channel](#sound-channel)      |

In the clips, sound 2 of the Bite Bug is its bite.

#### Sound channel

A channel plays one sound at a time: a new sound on the same channel **cuts** the previous one. On two different channels, both are heard.

| `channel`                                      | Channel                                                                            |
|------------------------------------------------|------------------------------------------------------------------------------------|
| `01`, `02`, `04`, `08`, `10`, `20`, `40`, `80` | 9, 10, 11, 12, 13, 14, 15, 16. With several bits, the lowest one is used           |
| `00`, or no channel byte                       | The next free channel of 24 to 29: it does not cut anything as long as one is free |

Give the same channel to the sounds that must not overlap, like two cries of the same monster.

### `B5 <sound> <flags> [channel]`: sound of the entity
{: #op-b5 .no_toc }

One of the 7 sounds of this entity, from the [battle actor sound table](../../battle-actor-sounds/).

| Parameter | Meaning                                                       |
|-----------|---------------------------------------------------------------|
| `sound`   | Number of the sound of this entity, 0 to 6                    |
| `flags`   | Flags: see [the table above](#sounds-and-texts)               |
| `channel` | Only if `flags` has 0x02: the [sound channel](#sound-channel) |

| Bytes      | From where                                    | Sound                                                                                           |
|------------|-----------------------------------------------|-------------------------------------------------------------------------------------------------|
| `B5 02 00` | Its own side: a monster is louder on the left | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b5_own.mp3"></audio>    |
| `B5 02 01` | The target's side: louder on the right        | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b5_target.mp3"></audio> |
| `B5 02 04` | Centred                                       | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b5_centre.mp3"></audio> |

**Example** (GIM52A, sequence 8): `B5 00 06 02`. In its entrance: sound 0 of the entity, centred. Half of the monsters do it.

### `B6 <sound> <flags> [channel]`: sound of the entity
{: #op-b6 .no_toc }

The same as `B5`: both run the same code.

| Parameter | Meaning                                                       |
|-----------|---------------------------------------------------------------|
| `sound`   | Number of the sound of this entity, 0 to 6                    |
| `flags`   | Flags: see [the table above](#sounds-and-texts)               |
| `channel` | Only if `flags` has 0x02: the [sound channel](#sound-channel) |

| Bytes      | Sound                                                                                    |
|------------|------------------------------------------------------------------------------------------|
| `B6 02 04` | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b6.mp3"></audio> |

**Example** (Mesmerize, sequence 12): `B6 04 00`. Its sound 4, from its own side.

### `B8 <sound> <flags> [channel]`: general sound
{: #op-b8 .no_toc }

A sound of the general [audio list]({{site.baseurl}}/technical-reference/miscellaneous/audio-audiodataudiofmt/).

| Parameter | Meaning                                                       |
|-----------|---------------------------------------------------------------|
| `sound`   | Number of the sound in the audio list                         |
| `flags`   | Flags: see [the table above](#sounds-and-texts)               |
| `channel` | Only if `flags` has 0x02: the [sound channel](#sound-channel) |

| Bytes      | What                           | Sound                                                                                       |
|------------|--------------------------------|---------------------------------------------------------------------------------------------|
| `B8 0D 04` | Sound 13, heard in many deaths | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b8_0d.mp3"></audio> |
| `B8 11 04` | Sound 17, a common hit         | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b8_11.mp3"></audio> |

**Example** (GIM52A, sequence 3): `B8 0D 02 08`. In its death: general sound 13, from the side of the monster.

### `97 <sound> <flags> [channel]`: sound of the entity, or miss
{: #op-97 .no_toc }

Like `B5`, but plays the miss sound (31) instead when the attack missed.

| Parameter | Meaning                                                       |
|-----------|---------------------------------------------------------------|
| `sound`   | Number of the sound of this entity, 0 to 6                    |
| `flags`   | Flags: see [the table above](#sounds-and-texts)               |
| `channel` | Only if `flags` has 0x02: the [sound channel](#sound-channel) |

| Bytes      | The attack     | Sound                                                                                         |
|------------|----------------|-----------------------------------------------------------------------------------------------|
| `97 02 04` | Hits: the bite | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_97_hit.mp3"></audio>  |
| `97 02 04` | Misses         | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_97_miss.mp3"></audio> |

**Example** (GIM52A, sequence 14): `97 02 01`. His sound 2 from the target's side, or the miss sound.

### `98 <sound> <flags> [channel]`: general sound, or miss
{: #op-98 .no_toc }

Like `B8`, but plays the miss sound (31) instead when the attack missed.

| Parameter | Meaning                                                       |
|-----------|---------------------------------------------------------------|
| `sound`   | Number of the sound in the audio list                         |
| `flags`   | Flags: see [the table above](#sounds-and-texts)               |
| `channel` | Only if `flags` has 0x02: the [sound channel](#sound-channel) |

| Bytes      | The attack             | Sound                                                                                         |
|------------|------------------------|-----------------------------------------------------------------------------------------------|
| `98 11 04` | Hits: general sound 17 | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_98_hit.mp3"></audio>  |
| `98 11 04` | Misses                 | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_98_miss.mp3"></audio> |

**Example** (Thrustaevis, sequence 12): `98 11 01`. General sound 17 from the target's side, or the miss sound.

### `BB`: print the name of the attack
{: #op-bb .no_toc }

Print the name of the attack, if there is one to print. Nearly all attacks start with it.

![BB prints the name of the attack at the top of the screen: Sand Shake]({{site.baseurl}}/assets/animseq/op_bb.jpg)

### `91 <text> <frames>`: print a text of the monster
{: #op-91 .no_toc }

Print one of the texts of the monster.

| Parameter | Meaning                                  |
|-----------|------------------------------------------|
| `text`    | Number of the text in the monster's file |
| `frames`  | Number of frames, 15 per second          |

![Opcode 91 03 2D: the text window over the battle]({{site.baseurl}}/assets/animseq/op_91.jpg)

**Example** (Ifrit, sequence 13): `91 02 1E`. Print his text 2 for 30 frames (2 s).

## Other opcodes

- [`AB <bar> .. A1`: Renzokuken and gunblade triggers](#op-ab)
- [`9D`: mark as dead](#op-9d)
- [`82`: share more statuses with the linked parts](#op-82)
- [`BC <byte>`, `87` to `8F`, `B3`: nothing](#op-nothing)

### `AB <bar> .. A1`: Renzokuken and gunblade triggers
{: #op-ab .no_toc }

Reads the opcodes that follow, up to `A1`, without running them, and adds the lengths of their animations: that gives the moments of the R1 trigger. `A0` separates two windows. The same opcodes then run normally.

| Parameter | Meaning                                             |
|-----------|-----------------------------------------------------|
| `bar`     | 00 = no bar, 01 = show the trigger bar              |
| then      | Numbers of the animations, `A0` between two windows |
| `A1`      | End of the list                                     |

![Opcode AB with 01: the trigger bar of Renzokuken, empty, with a window coming, then hit in time]({{site.baseurl}}/assets/animseq/op_ab.jpg)

<video controls loop playsinline preload="none" width="520" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_ab.jpg" src="{{site.baseurl}}/assets/animseq/vid_ab.mp4"></video>

Renzokuken uses `AB 01`, from its own files. The normal attacks of Squall and Seifer use `AB 00`: the same windows, without the bar.

**Example** (Seifer in the party, sequence 25): `AB 00` `1C 1D 21 22` `A0 23` `1E 1F 20` `A1`. Two windows: animations 1C, 1D, 21, 22, then 23, 1E, 1F, 20.

### `9D`: mark as dead
{: #op-9d .no_toc }

Mark this entity as dead and not targetable in the battle data. Nothing shows on screen.

**Example** (PuPu, sequence 3): `9D` `A3`. In its death: marked as dead, and this sequence becomes the base one.

### `82`: share more statuses with the linked parts
{: #op-82 .no_toc }

For a [multi-part monster](#multi-part-monsters-opcode-90): a status given to this entity shows on its linked parts too, for five more statuses: Petrify, Zombie, Aura, Curse and Invincible. Without `82`, these only show on the entity itself.

![Seifer gets Zombie: with 82 his gunblade turns green too, without 82 only he does]({{site.baseurl}}/assets/animseq/op_82.jpg)

Which statuses are shared:

| Statuses                                                                | Linked parts   |
|-------------------------------------------------------------------------|----------------|
| Petrify, Zombie, Aura, Curse, Invincible                                | Only with `82` |
| Poison, Darkness, Silence, Berserk, Sleep, Slow Petrify, Doom           | Never          |
| The others: Haste, Slow, Stop, Float, Confuse, Defend, dead, ejected... | Always         |

**Example** (Seifer, c0m085, sequence 8): `90 04` `82`. In his entrance, right after the link with his gunblade. Only Seifer and Abadon use it.

### `BC <byte>`, `87` to `8F`, `B3`: nothing
{: #op-nothing .no_toc }

They are skipped, and the next opcode runs on the same frame. `BC` has one parameter, the others none.

## Calculations

- [`C0` to `C3`: set the value](#op-c0)
- [`C4` to `C7`: add](#op-c4)
- [`C8` to `CB`: subtract](#op-c8)
- [`CC` to `CF`: multiply](#op-cc)
- [`D0` to `D3`: divide](#op-d0)
- [`D4` to `D7`: keep the common bits](#op-d4)
- [`D8` to `DB`: add bits](#op-d8)
- [`DC` to `DF`: switch bits](#op-dc)
- [`E0` to `E3`: remainder of a division](#op-e0)
- [`E4`: never use it](#op-e4)

A sequence has one **current value**. `C0` to `E3` change it, the jumps test it, and `E5` writes it to a variable.

Each operation has 4 opcodes, one per kind of parameter. In the examples, variable 1 is 30. An unsigned byte goes from 0 to 255, a signed one from -128 to 127: `C8` is 200 or -56.

`C3 0F C5 64 E5 0F` = variable 0x0F + 100.

### `C0` to `C3`: set the value
{: #op-c0 .no_toc }

| Opcode | Parameter              | Example             | Calculation | Result | Used by the original game |
|--------|------------------------|---------------------|-------------|--------|---------------------------|
| `C0`   | 2 bytes, signed        | `C0 E8 03 C0 2C 01` | 300         | 300    | yes                       |
| `C1`   | 1 byte, signed         | `C0 E8 03 C1 F9`    | -7          | -7     | yes                       |
| `C2`   | 1 byte, unsigned       | `C0 E8 03 C2 C8`    | 200         | 200    | yes                       |
| `C3`   | [variable](#variables) | `C0 E8 03 C3 01`    | 30          | 30     | yes                       |

`C1 FE E5 20` = value -2, written to variable 0x20.

### `C4` to `C7`: add
{: #op-c4 .no_toc }

| Opcode | Parameter              | Example             | Calculation | Result | Used by the original game |
|--------|------------------------|---------------------|-------------|--------|---------------------------|
| `C4`   | 2 bytes, signed        | `C0 E8 03 C4 2C 01` | 1000 + 300  | 1300   | yes                       |
| `C5`   | 1 byte, signed         | `C0 E8 03 C5 F9`    | 1000 + -7   | 993    | yes                       |
| `C6`   | 1 byte, unsigned       | `C0 E8 03 C6 C8`    | 1000 + 200  | 1200   | yes                       |
| `C7`   | [variable](#variables) | `C0 E8 03 C7 01`    | 1000 + 30   | 1030   | yes                       |

### `C8` to `CB`: subtract
{: #op-c8 .no_toc }

| Opcode | Parameter              | Example             | Calculation | Result | Used by the original game |
|--------|------------------------|---------------------|-------------|--------|---------------------------|
| `C8`   | 2 bytes, signed        | `C0 E8 03 C8 2C 01` | 1000 - 300  | 700    | yes                       |
| `C9`   | 1 byte, signed         | `C0 E8 03 C9 F9`    | 1000 - -7   | 1007   | yes                       |
| `CA`   | 1 byte, unsigned       | `C0 E8 03 CA C8`    | 1000 - 200  | 800    | yes                       |
| `CB`   | [variable](#variables) | `C0 E8 03 CB 01`    | 1000 - 30   | 970    | yes                       |

### `CC` to `CF`: multiply
{: #op-cc .no_toc }

| Opcode | Parameter              | Example             | Calculation | Result | Used by the original game |
|--------|------------------------|---------------------|-------------|--------|---------------------------|
| `CC`   | 2 bytes, signed        | `C0 14 00 CC 2C 01` | 20 \* 300   | 6000   | yes                       |
| `CD`   | 1 byte, signed         | `C0 14 00 CD F9`    | 20 \* -7    | -140   | yes                       |
| `CE`   | 1 byte, unsigned       | `C0 14 00 CE C8`    | 20 \* 200   | 4000   | no                        |
| `CF`   | [variable](#variables) | `C0 14 00 CF 01`    | 20 \* 30    | 600    | yes                       |

### `D0` to `D3`: divide
{: #op-d0 .no_toc }

| Opcode | Parameter              | Example             | Calculation | Result | Used by the original game |
|--------|------------------------|---------------------|-------------|--------|---------------------------|
| `D0`   | 2 bytes, signed        | `C0 E8 03 D0 2C 01` | 1000 / 300  | 3      | yes                       |
| `D1`   | 1 byte, signed         | `C0 E8 03 D1 F9`    | 1000 / -7   | -142   | yes                       |
| `D2`   | 1 byte, unsigned       | `C0 E8 03 D2 C8`    | 1000 / 200  | 5      | no                        |
| `D3`   | [variable](#variables) | `C0 E8 03 D3 01`    | 1000 / 30   | 33     | yes                       |

The result is rounded toward 0: -999 / 200 = -4.

### `D4` to `D7`: keep the common bits
{: #op-d4 .no_toc }

| Opcode | Parameter              | Example             | Calculation     | Result | Used by the original game |
|--------|------------------------|---------------------|-----------------|--------|---------------------------|
| `D4`   | 2 bytes, signed        | `C0 3C 0F D4 2C 01` | 0x0F3C & 0x012C | 0x012C | yes                       |
| `D5`   | 1 byte, signed         | `C0 3C 0F D5 F9`    | 0x0F3C & 0xFFF9 | 0x0F38 | yes                       |
| `D6`   | 1 byte, unsigned       | `C0 3C 0F D6 C8`    | 0x0F3C & 0x00C8 | 0x0008 | no                        |
| `D7`   | [variable](#variables) | `C0 3C 0F D7 01`    | 0x0F3C & 0x001E | 0x001C | no                        |

Used to read one flag: `C3 08 D5 10` keeps only flag 0x10 of variable 8.

### `D8` to `DB`: add bits
{: #op-d8 .no_toc }

| Opcode | Parameter              | Example             | Calculation      | Result | Used by the original game |
|--------|------------------------|---------------------|------------------|--------|---------------------------|
| `D8`   | 2 bytes, signed        | `C0 3C 0F D8 2C 01` | 0x0F3C \| 0x012C | 0x0F3C | yes                       |
| `D9`   | 1 byte, signed         | `C0 3C 0F D9 F9`    | 0x0F3C \| 0xFFF9 | 0xFFFD | yes                       |
| `DA`   | 1 byte, unsigned       | `C0 3C 0F DA C8`    | 0x0F3C \| 0x00C8 | 0x0FFC | yes                       |
| `DB`   | [variable](#variables) | `C0 3C 0F DB 01`    | 0x0F3C \| 0x001E | 0x0F3E | no                        |

Used to raise a flag: `C3 08 D9 08 E5 08` raises flag 0x08 of variable 8.

### `DC` to `DF`: switch bits
{: #op-dc .no_toc }

| Opcode | Parameter              | Example             | Calculation     | Result | Used by the original game |
|--------|------------------------|---------------------|-----------------|--------|---------------------------|
| `DC`   | 2 bytes, signed        | `C0 3C 0F DC 2C 01` | 0x0F3C ^ 0x012C | 0x0E10 | yes                       |
| `DD`   | 1 byte, signed         | `C0 3C 0F DD F9`    | 0x0F3C ^ 0xFFF9 | 0xF0C5 | yes                       |
| `DE`   | 1 byte, unsigned       | `C0 3C 0F DE C8`    | 0x0F3C ^ 0x00C8 | 0x0FF4 | no                        |
| `DF`   | [variable](#variables) | `C0 3C 0F DF 01`    | 0x0F3C ^ 0x001E | 0x0F22 | no                        |

Used to clear a flag that is on: `C3 08 DD 10 E5 08`.

### `E0` to `E3`: remainder of a division
{: #op-e0 .no_toc }

| Opcode | Parameter              | Example             | Calculation | Result | Used by the original game |
|--------|------------------------|---------------------|-------------|--------|---------------------------|
| `E0`   | 2 bytes, signed        | `C0 E8 03 E0 2C 01` | 1000 % 300  | 100    | no                        |
| `E1`   | 1 byte, signed         | `C0 E8 03 E1 F9`    | 1000 % -7   | 6      | yes                       |
| `E2`   | 1 byte, unsigned       | `C0 E8 03 E2 C8`    | 1000 % 200  | 0      | no                        |
| `E3`   | [variable](#variables) | `C0 E8 03 E3 01`    | 1000 % 30   | 10     | no                        |

The result has the sign of the value: -999 % 200 = -199.

### `E4`: never use it
{: #op-e4 .no_toc }

It was meant to put the value to 0, but it never moves on to the next byte: **the game hangs**. Use `C1 00`.

## Jumps

- [`E6 <jump>`, `ED <jump:2>`: jump always](#op-e6)
- [`E7 <jump>`, `EE <jump:2>`: jump if value > 0](#op-e7)
- [`E8 <jump>`, `EF <jump:2>`: jump if value >= 0](#op-e8)
- [`E9 <jump>`, `F0 <jump:2>`: jump if value == 0](#op-e9)
- [`EA <jump>`, `F1 <jump:2>`: jump if value != 0](#op-ea)
- [`EB <jump>`, `F2 <jump:2>`: jump if value <= 0](#op-eb)
- [`EC <jump>`, `F3 <jump:2>`: jump if value < 0](#op-ec)

The jump is counted from the jump opcode itself: `E6 FF` goes 1 byte back. If the condition is false, the sequence goes on after the
parameter.

Each condition has two opcodes: the first one jumps up to 127 bytes away, the second one takes a 2 bytes distance, the low byte first:
`ED C8 00` goes 200 bytes further, `ED 38 FF` 200 bytes back.

![A loop: E7 F9 jumps 7 bytes back while the counter is above 0. A condition: EA 04 jumps over AC 00 when the value is not 0]({{site.baseurl}}/assets/animseq/flow_jumps.jpg)

### `E6 <jump>`, `ED <jump:2>`: jump always
{: #op-e6 .no_toc }

| Value | -5    | 0     | 5     |
|-------|-------|-------|-------|
|       | jumps | jumps | jumps |

**Example** (GIM52A, sequence 1): `E6 FF`. 1 byte back: the animation before it plays for ever.

### `E7 <jump>`, `EE <jump:2>`: jump if value > 0
{: #op-e7 .no_toc }

| Value | -5  | 0   | 5     |
|-------|-----|-----|-------|
|       | -   | -   | jumps |

**Example** (Squall, sequence 22): `E7 F7`. 9 bytes back while the counter is above 0: a loop.

### `E8 <jump>`, `EF <jump:2>`: jump if value >= 0
{: #op-e8 .no_toc }

| Value | -5  | 0     | 5     |
|-------|-----|-------|-------|
|       | -   | jumps | jumps |

### `E9 <jump>`, `F0 <jump:2>`: jump if value == 0
{: #op-e9 .no_toc }

| Value | -5  | 0     | 5   |
|-------|-----|-------|-----|
|       | -   | jumps | -   |

**Example** (GIM52A, sequence 11): `E9 0C`. 12 bytes further when the effect has not sent its signal, see [useful pieces](#useful-pieces).

### `EA <jump>`, `F1 <jump:2>`: jump if value != 0
{: #op-ea .no_toc }

| Value | -5    | 0   | 5     |
|-------|-------|-----|-------|
|       | jumps | -   | jumps |

**Example** (Squall, sequence 8): `EA 06`. 6 bytes further when variable 0x22 is not 1.

### `EB <jump>`, `F2 <jump:2>`: jump if value <= 0
{: #op-eb .no_toc }

| Value | -5    | 0     | 5   |
|-------|-------|-------|-----|
|       | jumps | jumps | -   |

### `EC <jump>`, `F3 <jump:2>`: jump if value < 0
{: #op-ec .no_toc }

| Value | -5    | 0   | 5   |
|-------|-------|-----|-----|
|       | jumps | -   | -   |

## Variables

- [`E5 <variable>`: write a variable](#op-e5)
- [List of the variables](#list-of-the-variables)
- [Ending an attack early (0x08, flag 0x80)](#ending-an-attack-early-0x08-flag-0x80)
- [Distances (0x10, 0x11 and 0x2A)](#distances-0x10-0x11-and-0x2a)
- [Showing and hiding parts (E5 0x20)](#showing-and-hiding-parts-e5-0x20)
- [Moving the model (0x0D to 0x0F)](#moving-the-model-0x0d-to-0x0f)
- [Jumping in an arc (0x12)](#jumping-in-an-arc-0x12)
- [Moving the weapon (0x14 to 0x16)](#moving-the-weapon-0x14-to-0x16)
- [Walking on the stage (0x2C)](#walking-on-the-stage-0x2c)
- [Turning (0x17)](#turning-0x17)
- [Size (0x24 to 0x27)](#size-0x24-to-0x27)
- [Bones of the effects (0x1D and 0x1E)](#bones-of-the-effects-0x1d-and-0x1e)
- [Examples of the variables](#examples-of-the-variables)

### `E5 <variable>`: write a variable
{: #op-e5 .no_toc }

Write the current value to a variable. To read one, use `C3` or another opcode of the last line of each
[calculation](#calculations).

### List of the variables

Read them with `C3` (and `C7`, `CB`... the last line of each [calculation](#calculations)), write them with `E5`. A variable that cannot be read gives 0.

| Variable    | Read gives                                                                                                                                 | Write does                                                                                     |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| 0x00 - 0x07 | Free variables, kept with the entity from one sequence to the next                                                                         | same                                                                                           |
| 0x08        | [Battle state controller flags]({{site.baseurl}}/technical-reference/list/battle-animation-state/#battle-state-controller-flags-some_flag) | same                                                                                           |
| 0x09        | Current frame of the animation                                                                                                             |                                                                                                |
| 0x0A        | Number of frames of the animation                                                                                                          |                                                                                                |
| 0x0B        | [Base sequence](#how-a-sequence-runs)                                                                                                      | same                                                                                           |
| 0x0C        | Random number, 0 to 32767                                                                                                                  |                                                                                                |
| 0x0D        | Offset of the model, sideways                                                                                                              | same, see [below](#moving-the-model-0x0d-to-0x0f)                                              |
| 0x0E        | Offset of the model, height (negative = up)                                                                                                | same                                                                                           |
| 0x0F        | Offset of the model, forward (negative = toward the target)                                                                                | same                                                                                           |
| 0x10        | Distance to the target, 1000 if it is itself                                                                                               |                                                                                                |
| 0x11        | The same less the radius of both models: how far to run to touch it                                                                        |                                                                                                |
| 0x12        | Last sine calculated                                                                                                                       | Calculates the sine of the value (4096 = a full turn; result 4096 = 1.0)                       |
| 0x13        | Last cosine calculated                                                                                                                     | Calculates the cosine                                                                          |
| 0x14 - 0x16 | Offset of the weapon on X, Y, Z. See [below](#moving-the-weapon-0x14-to-0x16). 0 without weapon                                            | same                                                                                           |
| 0x17        | Direction the entity faces, 0 to 4095                                                                                                      | same, see [below](#turning-0x17)                                                               |
| 0x18        | Slot of the target                                                                                                                         |                                                                                                |
| 0x19        | 2 if the hit on the current target is critical, else 0                                                                                     |                                                                                                |
| 0x1A        | Direction from the target to the attacker                                                                                                  |                                                                                                |
| 0x1B        | Its own slot                                                                                                                               |                                                                                                |
| 0x1C        | Neutral direction: 2048 for a monster; for a character 0, or 4096 if it is closer                                                          |                                                                                                |
| 0x1D        |                                                                                                                                            | Bone of the hit effects, see [below](#bones-of-the-effects-0x1d-and-0x1e)                      |
| 0x1E        |                                                                                                                                            | Bone of the selection cursor and of the sounds                                                 |
| 0x1F        | [Animation status flags]({{site.baseurl}}/technical-reference/list/battle-animation-state/#entity-animation-status-flags-anim_status)      |                                                                                                |
| 0x20        |                                                                                                                                            | Shows or hides a model part, see [below](#showing-and-hiding-parts-e5-0x20)                    |
| 0x21        |                                                                                                                                            | Same as 0x30                                                                                   |
| 0x22        | Back attack or preemptive strike                                                                                                           |                                                                                                |
| 0x23        | Camera shot being played, 0 if none                                                                                                        |                                                                                                |
| 0x24        | Size of the model, 4096 = normal                                                                                                           | same, see [below](#size-0x24-to-0x27)                                                          |
| 0x25 - 0x27 | Size on X (width), Y (height), Z (depth), 4096 = normal                                                                                    | same                                                                                           |
| 0x28        | 1 while a magic, GF or limit effect runs                                                                                                   |                                                                                                |
| 0x29        | Number of targets of the action, missed ones included                                                                                      |                                                                                                |
| 0x2A        | Radius of the model, used by 0x11                                                                                                          | same                                                                                           |
| 0x2B        |                                                                                                                                            | [Camera category](../information-stats/#byte-246-camera-category) read by the camera sequences |
| 0x2C        | Original position, Z                                                                                                                       | Moves the entity there on Z, and makes it its original position                                |
| 0x2D        |                                                                                                                                            | Height of the **target**, 4096 = normal: flattens it                                           |
| 0x2E        | 1 if another entity is busy: its sequence cannot be interrupted, or it is fading. Dead, stopped and petrified ones do not count            |                                                                                                |
| 0x2F        |                                                                                                                                            | Value read by battle stage 137 (Edea's room)                                                   |
| 0x30        |                                                                                                                                            | Tilts the **target** forward or backward                                                       |
| 0x31        |                                                                                                                                            | Turns the **target** left or right                                                             |
| 0x32        |                                                                                                                                            | Leans the **target** to one side                                                               |
| 0x33        | Encounter id                                                                                                                               |                                                                                                |
| 0x34        |                                                                                                                                            | Height of the **target's** position (negative = up)                                            |
| 0x35        | Height of the target's cursor bone above its base                                                                                          |                                                                                                |
| 0x36        | Height of the target's hit bone above its base                                                                                             |                                                                                                |
| 0x37        | Not 0 if the entity is invisible                                                                                                           |                                                                                                |
| 0x78 - 0x7F | Free variables. The main and the background sequence each have their own 8                                                                 | same                                                                                           |
| 0xF0 - 0xFF | Free variables, lost at the next pause                                                                                                     | same                                                                                           |

**Do not write 0x80 to 0xEF**: only the last 16 have room, the others overwrite the memory of the interpreter itself and can crash the
game. The original game only uses 0xFB to 0xFF.

### Ending an attack early (0x08, flag 0x80)

`C3 08` `DA 80` `E5 08` tells the game that a **physical attack is over**, while its sequence goes on: usually right after `AA`, before the way back.
Without it, the attack is over when the sequence ends.

<video controls muted loop playsinline preload="none" width="488" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_f80.jpg" src="{{site.baseurl}}/assets/animseq/vid_f80.mp4"></video>

The Bite Bug has attacked and its sequence goes on for 13 seconds. Squall casts Cure on himself: at once with the flag, only at the end of the sequence without it.

The next action can then start at once, if it does not need the attacker: it still waits when its own attacker or one of its targets is busy.

### Distances (0x10, 0x11 and 0x2A)

![0x10 goes from centre to centre, 0x11 from edge to edge, 0x2A is the radius of the attacker]({{site.baseurl}}/assets/animseq/var_10_11.jpg)

### Showing and hiding parts (E5 0x20)

A positive value N **shows** part N - 1, a negative value -N **hides** it. Everything is shown when the battle starts.

![Fastitocalon with all its parts, then with value -2, -3 and -4: body, one claw and the other claw hidden]({{site.baseurl}}/assets/animseq/var_20.jpg)

Fastitocalon hides its body and both claws to leave only its fin out of the ground, and shows them when it comes out.

### Moving the model (0x0D to 0x0F)

The three offsets follow the direction the entity faces, not the stage.

![Raijin with offsets on 0x0D, 0x0E and 0x0F]({{site.baseurl}}/assets/animseq/var_0d_0f.jpg)

This is how an attacker runs or jumps to its target: `92` turns it to face the target, the sequence reads the distance (0x11), then
writes a growing part of it, negated, to 0x0F on each frame. See the [example](#example-the-attack-of-the-bite-bug).

### Jumping in an arc (0x12)

![Raijin goes up and down along an arc, his shadow stays on the ground]({{site.baseurl}}/assets/animseq/var_12.jpg)

<video controls muted loop playsinline preload="none" width="320" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_12.jpg" src="{{site.baseurl}}/assets/animseq/vid_12.mp4"></video>

On each frame, 0x12 receives an angle that grows from 0 to 2048 (half a turn). The sine read back goes from 0 to 4096 and back to 0:
multiplied by the height and divided by 4096, it goes to 0x0E.

### Moving the weapon (0x14 to 0x16)

![Squall's gunblade moved to each side with 0x14, up and down with 0x15]({{site.baseurl}}/assets/animseq/var_14_16.jpg)

The weapon leaves the hand and keeps following it at that distance: add to the value read rather than replace it. The original
sequences never do it. Not in the picture: 0x16, forward and backward.

### Walking on the stage (0x2C)

![Tonberry walks toward Squall with E5 0x2C, 12 units on each frame]({{site.baseurl}}/assets/animseq/var_2c.jpg)

<video controls muted loop playsinline preload="none" width="560" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_2c.jpg" src="{{site.baseurl}}/assets/animseq/vid_2c.mp4"></video>

`C3 2C C5 0C E5 2C`, once per frame: Tonberry's slow walk. Only the Tonberries use this variable. A monster comes closer when it grows, as the
party stands on the positive side of Z.

### Turning (0x17)

4096 is a full turn. Neutral is **0 for the party and 2048 for monsters**.

![Raijin with 0x17 at 2048, 3072, 4096 and 1024]({{site.baseurl}}/assets/animseq/var_17.jpg)

- **It is a direction, not a movement.** To turn little by little, read it, add to it and write it back.
- **It lasts** until something else writes it.
- **These put it back to neutral:** the end of the sequence (`A2`), `AC`, `92` with several targets or itself, and the start of a magic
  effect.
- **`92` with one target replaces it** by the direction of that target: write 0x17 after `92`, never before.
- **It does not show** on an entity kept in profile with `9C`, nor on a part linked with
  `90`, which copies the direction of the first part.

0x31 is the same on the target, with 0x30 and 0x32 for the two other axes. They come back to neutral when the target ends its own
sequence.

![Quistis as the target: turned with 0x31, tilted with 0x30, leaned aside with 0x32]({{site.baseurl}}/assets/animseq/var_30_32.jpg)

0x2D and 0x34 change the height of the target and its place in the air. The target keeps them until something writes them again: put 4096
and the old height back.

![Quistis as the target: flattened and stretched with 0x2D, in the air with 0x34]({{site.baseurl}}/assets/animseq/var_2d_34.jpg)

### Size (0x24 to 0x27)

![Raijin at one and a half size with 0x24, then twice as wide, high and deep with 0x25, 0x26 and 0x27]({{site.baseurl}}/assets/animseq/var_24_27.jpg)

### Bones of the effects (0x1D and 0x1E)

Each model has a bone for the hit effects and one for the selection cursor, from which its sounds come too. A sequence can change them,
for a monster that opens or lies down. Add 0x80 to the bone number for its tip instead of its joint.

![The same effect after 0x1D was set to the chest, a leg, the staff by the hand and the staff toward its tip]({{site.baseurl}}/assets/animseq/var_1d.jpg)

![The selection hand on Raijin after 0x1E was set to the staff, then to a foot]({{site.baseurl}}/assets/animseq/var_1e.jpg)

### Examples of the variables

| Bytes                                    | From                     | What it does there                                              |
|------------------------------------------|--------------------------|-----------------------------------------------------------------|
| `C3 07 C9 01 E5 07`                      | PuPu, 12                 | Variable 7 counts down, from one frame to the next              |
| `C3 08 D9 08 E5 08`                      | Bite Bug                 | Raise flag 0x08: wait for the end of the animation              |
| `C3 0C E1 1E E5 7F`                      | Blobra, 8                | 0x7F = random number from 0 to 29                               |
| `C3 0E C5 32 E5 0E`                      | Sorceress (c0m115), 13   | On each frame, 50 lower: she comes down                         |
| `C3 11 C9 64 E5 FF`                      | GIM52A, 14               | Temporary variable FF = distance to touch the target, less 100  |
| `E5 12` `C0 88 13 CF 12`                 | Buel, 8                  | Sine of the value, then 5000 times this sine: an arc in the air |
| `C3 1C E5 17`                            | Abyss Worm, 14           | Turn to the neutral direction                                   |
| `C3 19 E5 7F C1 00 CB 7F EA 07`          | Tonberry, 13             | Critical hit: jump over the normal hit effect to a stronger one |
| `C1 0A E5 1D`                            | Snow Lion, 8             | Hit effects on bone 10                                          |
| `C1 01 E5 1E`                            | Blobra, 8                | Selection cursor on bone 1                                      |
| `C1 FE E5 20`                            | Fastitocalon, 8          | Hide part 1                                                     |
| `C3 22 E5 7F C1 01 CB 7F EA 06`          | Squall, 8                | Skip his entrance if the party strikes first: `AC 00` follows   |
| `C3 23 E5 7F C1 00 CB 7F EA 17`          | Bomb, 14                 | Is a camera shot being played?                                  |
| `C3 24 E5 03`                            | Bomb, 14                 | Keep its size in variable 3, before growing                     |
| `E5 25` `C3 25 E5 27`                    | Blood Soul, 3            | In its death: thinner on each frame, X and Z together           |
| `C3 2A CD 03 E5 2A`                      | Fastitocalon (c0m021), 8 | Radius x 3                                                      |
| `C1 01 E5 2B`                            | Fastitocalon, 15         | Other camera category once it is out of the ground              |
| `C3 2C C5 0C E5 2C`                      | Tonberry, 12             | 12 closer on each frame, 41 times: its slow walk                |
| `C0 00 02 E5 2D` ... `C0 00 10 E5 2D`    | Jumbo Cactuar, 14        | The target is flattened to 1/8 of its height, then normal again |
| `C3 2E E5 7F C1 00 CB 7F EA 06`          | Vysage, 14               | Wait until nobody else is busy                                  |
| `C1 01 E5 2F`                            | Sorceress (c0m117), 15   | A signal for the stage                                          |
| `E5 32`                                  | Gesper, 14               | Lean the target it has sucked in                                |
| `C3 33 E5 7F C0 F1 03 CB 7F EA 06 A7 2A` | Gunblade (c0m082), 8     | In encounter 1009, go to sequence 42                            |
| `E5 34`                                  | Gesper, 14               | Lift the target, then put it down                               |
| `C3 37 E5 7F C1 00 CB 7F EA 22`          | Jelleye, 8               | Skip its entrance if it is invisible                            |

**Never used by the original game.** 0x05, 0x06, 0x13 to 0x16, 0x1A, 0x1B, 0x28, 0x30, 0x31, 0x36, and 0x78 to 0x7D. What some of them give:

| Bytes                  | What                                                               | Result                                                                                         |
|------------------------|--------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| `C0 00 04 E5 13 C3 13` | 0x13: cosine of 1024, a quarter turn                               | 0. It gives 4096 for the angle 0 and -4096 for 2048                                            |
| `92 00 C3 1A`          | 0x1A: from the target to a lone monster in front of two characters | 3872 for slot 0, 224 with `92 01`: the same angle on each side of 0                            |
| `C3 1B`                | 0x1B: its own slot                                                 | 3, the first monster                                                                           |
| `C3 28`                | 0x28, read on each frame while Squall casts Fire                   | 0, then 1 for the 32 frames of the effect, then 0                                              |
| `92 00 C3 36`          | 0x36: hit bone of Quistis                                          | -1006 (negative = up). It stays the same when `E5 0x34` lifts her: it is counted from her base |

## Multi-part monsters (opcode 90)

### `90 <link>`: link two entities
{: #op-90 .no_toc }

| Parameter | Meaning                                                                                                             |
|-----------|---------------------------------------------------------------------------------------------------------------------|
| `link`    | Less than 3: break the chain. 03 to 0F: link to this slot. 10 and more: link to the loaded monster with this com_id |

Link the entity to another one. Two effects: a sequence started on one of them starts **with the same number on every part**, and every part takes the position and
the direction of the first one.

![With opcode 90 the gunblade follows Seifer's moves; without it, it stays where it was]({{site.baseurl}}/assets/animseq/op_90.jpg)

<video controls muted loop playsinline preload="none" width="656" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_90.jpg" src="{{site.baseurl}}/assets/animseq/vid_90.mp4"></video>

The second line is a test with `90` removed from both files.

Some monsters are drawn as several monsters of the same encounter, tied together by opcode `90`.
Seifer is one: his files (c0m085-c0m087, c0m128) hold his body only, the same mesh as his character
file `d6c014`. His gunblade is a separate monster named **Gunblade** (c0m082, or c0m142 with c0m087),
placed at the same position in the encounter and not targetable. Monsters never get a weapon
file: only characters do.

| What                     | How the game does it                                                                                                                                                                                                                                                                            |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The link                 | `90` puts the entity in a circular chain. Seifer links himself to slot 4 (the Gunblade's encounter slot 1), the Gunblade links itself to slot 3                                                                                                                                                 |
| Sequences                | The game starts a sequence on the whole chain: each part starts **its own** sequence with the same index. A part plays the animations of its sequence N, not the head's animation numbers (c0m087's sequence 0 plays anim 0, its Gunblade c0m142's sequence 0 plays anim 13)                    |
| Position and orientation | on each frame, each part copies the position, direction and size of the chain head, the lowest slot                                                                                                                                                                                             |
| Pose                     | each part poses its own skeleton with its own animation, its own skeleton scale (skeleton header +2) and its own root track. The Gunblade's scale is 195 for Seifer's 188, and its root track is stored divided by the same ratio, so it lands exactly where `d6w033` lands on character Seifer |
| Statuses                 | A status given to the head shows on its parts too, except some: see [`82`](#op-82)                                                                                                                                                                                                              |
| Scan                     | `MAG_040_SCAN_FindScannedEntities` takes the whole chain of the scanned monster, so the Scan screen shows and turns the parts with it                                                                                                                                                           |

Linked monsters of the vanilla encounters (scene.out), found from the opcode `90` of their sequences:

| Head                    | Parts                                     | Encounters |
|-------------------------|-------------------------------------------|------------|
| Seifer (c0m085, c0m086) | Gunblade (c0m082)                         | 195, 119   |
| Seifer (c0m087)         | Gunblade (c0m142)                         | 120        |
| Seifer (c0m128)         | Gunblade (c0m082)                         | 795        |
| Fake President (c0m075) | Gerogero (c0m034)                         | 104        |
| Fake President (c0m075) | Gunblade (c0m142)                         | 832        |
| Abadon (c0m103)         | Abadon (c0m104)                           | 216        |
| Mobile Type 8 (c0m105)  | Left Probe (c0m106), Right Probe (c0m107) | 794        |
| Adel (c0m112)           | Rinoa (c0m113)                            | 796        |

FF8UltimateEditor's Ifrit 3D view and Xu's Scan preview draw a monster's linked parts when
scene.out is open.

## Useful pieces

These are found in nearly every file.

**Do something N times, once per frame.** 0x7F counts down; the last byte jumps back to the start of the loop.

`C1 0F E5 7F` `...` `A1` `C3 7F C5 FF E5 7F` `E7 <jump>`

**Compare a variable with a number.** The value becomes number - variable: `EA` jumps when they are different, `E9` when they are equal.

`C3 <variable> E5 7F` `C1 <number> CB 7F` `EA <jump>`

**Start the idle at a random frame**, here 0 to 29, so that two identical monsters do not move together. About half of the monsters do it,
in their idle (sequence 1) or at the end of their entrance (8).

`C3 0C E1 1E E5 7F` `BA` `C3 7F C5 FF E5 7F` `E7 F9`

**Wait for the magic effect** (flag 0x10), then clear the flag. The next opcode, `C3 08 D9 20 E5 08`, lets the effect go on.

`C3 08 D5 10 E5 7F` `C1 00 CB 7F` `E9 0C` `C3 08 DD 10 E5 08` `E6 07` `E6 02` `A1` `E6 E7`

## Example: the attack of the Bite Bug

Its normal attack: it flies to the target, bites three times and flies back.

![The Bite Bug flies to Squall, bites him, the damage shows, and it flies back]({{site.baseurl}}/assets/animseq/ex_bite_bug.jpg)

<video controls loop playsinline preload="none" width="520" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_bite.jpg" src="{{site.baseurl}}/assets/animseq/vid_bite.mp4"></video>

**Fly to the target**

| Bytes                           | Meaning                                                                          |
|---------------------------------|----------------------------------------------------------------------------------|
| `C3 11` `C5 64` `E5 FF`         | FF = how far to go: distance to touch the target, + 100                          |
| `C1 00` `CB FF` `E5 02`         | variable 2 = - FF: negative = toward the target                                  |
| `BB`                            | Print the name of the attack                                                     |
| `08`                            | Play animation 08 and wait                                                       |
| `A0 09`                         | Play animation 09 (flying) without waiting                                       |
| `C3 0A` `E5 7F`                 | 7F = number of frames of this animation: the loop runs once per frame            |
| `C3 02` `C9 00` `E5 FF`         | *Start of the loop.* FF = variable 2                                             |
| `C3 FF` `CF 09` `E5 FE`         | FE = FF \* current frame                                                         |
| `C3 FE` `D3 0A` `E5 FD`         | FD = FE / number of frames: from 0 to the whole way                              |
| `C1 00` `C7 FD` `E5 0F`         | Forward offset = FD: the model slides to the target                              |
| `A1`                            | Wait for the next frame                                                          |
| `C3 7F` `C5 FF` `E5 7F` `E7 E1` | 7F = 7F - 1. While it is above 0, back to the start of the loop, 31 bytes before |

**Bite three times**

| Bytes                                 | Meaning                                                                                   |
|---------------------------------------|-------------------------------------------------------------------------------------------|
| `A0 0A` `B9 06`                       | Play animation 0A (bite), wait 6 frames                                                   |
| `97 02 01`                            | Sound 2 of the Bite Bug from the target's side, or the miss sound                         |
| `BF 04`                               | The target flinches: it plays its sequence 04                                             |
| `B4 1A 00` `B9 04`                    | Effect 1A on the target, wait 4 frames                                                    |
| `97 02 01` `BF 04` `B4 1A 00` `B9 04` | Second bite                                                                               |
| `97 02 01` `B4 1A 00`                 | Third bite                                                                                |
| `AA`                                  | Apply the damage                                                                          |
| `C3 08` `DA 80` `E5 08`               | Raise flag 0x80: the action is over, the next one can start while the Bite Bug flies back |
| `C3 08` `D9 08` `E5 08` `A1`          | Raise flag 0x08: wait for the end of the animation                                        |

**Fly back**

| Bytes                                           | Meaning                                                      |
|-------------------------------------------------|--------------------------------------------------------------|
| `A0 0B` `C3 0A` `E5 7F`                         | Play animation 0B without waiting, 7F = its number of frames |
| `C1 00` `CB 02` `E5 FF`                         | *Start of the loop.* FF = the way back                       |
| `C3 FF` `CF 09` `E5 FE` `C3 FE` `D3 0A` `E5 FD` | FD = the part of it already done, as before                  |
| `C3 02` `C7 FD` `E5 0F` `A1`                    | Forward offset = variable 2 + FD                             |
| `C3 7F` `C5 FF` `E5 7F` `E7 E1`                 | Next turn of the loop                                        |
| `0C`                                            | Play animation 0C (landing) and wait                         |
| `A2`                                            | End: back to the idle sequence                               |

## Function addresses

FF8_EN.exe. The names are those of the IDA database; the older ones are still used by other pages and by FFNx's notes.

| Function                                | Address  | Older name                           | Description                                                                                                      |
|-----------------------------------------|----------|--------------------------------------|------------------------------------------------------------------------------------------------------------------|
| `AnimSeq_RunOpcodes`                    | 0x50DB40 | `computeAnimationSequence`           | The interpreter, shared by the entities and the camera: calculations and jumps                                   |
| `AnimSeq_UpdateEntityPerFrame`          | 0x504290 |                                      | Runs the background and main sequences of an entity, on each frame                                               |
| `AnimSeq_DispatchActionOpcode`          | 0x504BB0 |                                      | Opcodes below C0                                                                                                 |
| `AnimSeq_ReadSpecialVar_C3`             | 0x5044B0 |                                      | Reads a variable                                                                                                 |
| `AnimSeq_WriteSpecialVar_E5`            | 0x5048E0 |                                      | Writes a variable                                                                                                |
| `AnimSeq92_SetupTargetingContext`       | 0x50D300 |                                      | Opcode 92: distance, direction, turns the attacker                                                               |
| `AnimSeqB0B4_SpawnHitEffect`            | 0x505900 | `ProcessAttackerPostHitSequence`     | Opcodes B0 and B4                                                                                                |
| `AnimSeq_PlaySoundOpcode`               | 0x505AB0 | `linkedToSoundAnimSeq`               | Sound opcodes                                                                                                    |
| `BattleEntity_UpdateVisibilityFade`     | 0x50C110 |                                      | Fades of opcode A8                                                                                               |
| `BattleEntity_InitAnimationTask`        | 0x5027D0 | `initAnimationSequenceAtStartBattle` | Start of the battle: sequence 8, base sequence 1                                                                 |
| `BattleEntity_TickAnimationAndRender`   | 0x502AB0 | `pre_pre_linkedToAnimationSequence`  | Builds the position, direction and size of the entity on each frame; a linked part copies those of the first one |
| `BattleEntity_ResetRotation`            | 0x502070 | `resetBasedRotation`                 | Direction back to neutral                                                                                        |
| `AnimSeq_StartOnEntityOrChain`          | 0x505C00 | `QueueChainTransformation`           | Starts a sequence on an entity, or on every part of a multi-part monster                                         |
| `AnimSeq_StartSeqOnWholeChain_Task`     | 0x505C70 |                                      | Starts the same sequence number on each part                                                                     |
| `Battle_EntityChainLowest`              | 0x501FF0 |                                      | First part of a multi-part monster: the lowest slot                                                              |
| `BattleModel_BuildBoneMatricesFromPose` | 0x508C90 |                                      | Poses the skeleton: root bone and root position scaled by the skeleton scale                                     |

The three rotations are `int16` at entity +0x0C (X axis, 0x30), +0x0E (Y axis, 0x17 and 0x31) and +0x10 (Z axis, 0x32).
