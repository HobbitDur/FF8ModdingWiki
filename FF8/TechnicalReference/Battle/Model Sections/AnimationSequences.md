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

| Opcode      | The next opcode runs       |
|-------------|----------------------------|
| `00` - `7F` | when the animation is over |
| `A1`, `A9`  | on the next frame          |
| `B9 XX`     | XX frames later            |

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

## All the opcodes

| Opcodes     | What for                                              | Details                                                |
|-------------|-------------------------------------------------------|--------------------------------------------------------|
| `00` - `7F` | Play an animation and wait                            | [Animations](#animations)                              |
| `80`        | Step a dynamic texture                                | [Look of the model](#look-of-the-model)                |
| `81`        | Fade out a model part                                 | [Look of the model](#look-of-the-model)                |
| `82`        | Set an unread flag                                    | [Other opcodes](#other-opcodes)                        |
| `83` `84`   | Battle stage command, stage from black                | [Stage, camera and effects](#stage-camera-and-effects) |
| `85` `86`   | Show, hide the selection cursor                       | [Look of the model](#look-of-the-model)                |
| `90`        | Link the parts of a multi-part monster                | [Multi-part monsters](#multi-part-monsters-opcode-90)  |
| `91`        | Print a monster text                                  | [Sounds and texts](#sounds-and-texts)                  |
| `92` `93`   | Choose the target, start a sequence on another entity | [Hits and targets](#hits-and-targets)                  |
| `94`        | Toggle the shadow                                     | [Look of the model](#look-of-the-model)                |
| `95`        | Back to the original position                         | [Moving](#moving)                                      |
| `96`        | Camera shake                                          | [Stage, camera and effects](#stage-camera-and-effects) |
| `97` `98`   | Sounds with a miss check                              | [Sounds and texts](#sounds-and-texts)                  |
| `99`        | Footsteps                                             | [Stage, camera and effects](#stage-camera-and-effects) |
| `9A`        | Background sequence                                   | [Sequence flow](#sequence-flow)                        |
| `9B` `9C`   | Texture sprite from a variable, stay in profile       | [Look of the model](#look-of-the-model)                |
| `9D`        | Mark as dead                                          | [Other opcodes](#other-opcodes)                        |
| `9E`        | Move to an entity                                     | [Moving](#moving)                                      |
| `9F`        | Blink timeline                                        | [Look of the model](#look-of-the-model)                |
| `A0`        | Play an animation without waiting                     | [Animations](#animations)                              |
| `A1` - `A3` | Yield, end, base sequence                             | [Sequence flow](#sequence-flow)                        |
| `A4`        | Mark the animation as finished                        | [Animations](#animations)                              |
| `A5`        | Magic, GF or limit effect                             | [Stage, camera and effects](#stage-camera-and-effects) |
| `A6`        | Throw a model part away                               | [Look of the model](#look-of-the-model)                |
| `A7`        | Go to another sequence                                | [Sequence flow](#sequence-flow)                        |
| `A8`        | Fade the whole model                                  | [Look of the model](#look-of-the-model)                |
| `A9`        | Yield, model recalculated                               | [Sequence flow](#sequence-flow)                        |
| `AA`        | Apply the result to every target                      | [Hits and targets](#hits-and-targets)                  |
| `AB`        | Renzokuken trigger windows                            | [Other opcodes](#other-opcodes)                        |
| `AC`        | Restore the base model                                | [Sequence flow](#sequence-flow)                        |
| `AD` `AE`   | Carry the target                                      | [Moving](#moving)                                      |
| `AF`        | Start a sequence on the target                        | [Hits and targets](#hits-and-targets)                  |
| `B0`        | Hit effect on self                                    | [Hits and targets](#hits-and-targets)                  |
| `B1`        | Footsteps, other sound                                | [Stage, camera and effects](#stage-camera-and-effects) |
| `B2`        | Apply the result, next target                         | [Hits and targets](#hits-and-targets)                  |
| `B4`        | Hit effect on the target                              | [Hits and targets](#hits-and-targets)                  |
| `B5` `B6`   | Sound of the entity                                   | [Sounds and texts](#sounds-and-texts)                  |
| `B7`        | Apply the result to the current target                | [Hits and targets](#hits-and-targets)                  |
| `B8`        | General sound                                         | [Sounds and texts](#sounds-and-texts)                  |
| `B9`        | Wait                                                  | [Sequence flow](#sequence-flow)                        |
| `BA`        | One more animation frame                              | [Animations](#animations)                              |
| `BB`        | Print the name of the attack                          | [Sounds and texts](#sounds-and-texts)                  |
| `BC`        | Nothing                                               | [Other opcodes](#other-opcodes)                        |
| `BD` `BE`   | Texture sprite, eyes and blink                        | [Look of the model](#look-of-the-model)                |
| `BF`        | Make the target flinch                                | [Hits and targets](#hits-and-targets)                  |
| `C0` - `E3` | Calculate                                             | [Calculations](#calculations)                          |
| `E5`        | Write a variable                                      | [Variables](#variables)                                |
| `E6` - `F3` | Jump                                                  | [Jumps](#jumps)                                        |

The others (`87` - `8F`, `B3`) do nothing and have no parameter. The original game never uses `81`, `A4`, `B7`, `BC`, nor
`CE`, `D2`, `D6`, `D7`, `DB`, `DE`, `DF`, `E0`, `E2`, `E3`, `E4`, nor the jumps `EC` to `F3`. For the others, see
[an example of each opcode](#an-example-of-each-opcode).

## Animations

| Opcode      | Description                                                                                                                                                                                                                                                |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `00` - `7F` | Play this [animation](../model-animation/) and wait for its end                                                                                                                                                                                            |
| `A0 XX`     | Play animation XX **without waiting**: the next opcodes run at once, so the sequence can move the model while it plays. It loops until another animation starts. If XX is already playing it goes on undisturbed, unless it has just finished (flag 0x004) |
| `A4`        | Set the "animation finished" flag (0x004): the next `A0 XX` restarts XX even if it is already playing                                                                                                                                                      |
| `BA`        | Move the current animation on by one more frame                                                                                                                                                                                                            |

The flags are the [battle state controller flags]({{site.baseurl}}/technical-reference/list/battle-animation-state/#battle-state-controller-flags-some_flag).

In the pictures below, "hide" is `C1 FE E5 20`, which hides his staff, and 03 is his fall.

![03 then hide: the staff disappears after the fall. A0 03 then hide: it disappears at once]({{site.baseurl}}/assets/animseq/op_a0.jpg)

![A second A0 03 changes nothing while the animation plays; with A4 before it, the fall starts again]({{site.baseurl}}/assets/animseq/op_a4.jpg)

![With BA in the loop, the animation goes twice as fast]({{site.baseurl}}/assets/animseq/op_ba.jpg)

## Sequence flow

| Opcode  | Description                                                                                                                                                                                                                                                                    |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `A1`    | Stop for this frame, go on at the next opcode on the next one                                                                                                                                                                                                                  |
| `B9 XX` | Wait: the next opcode runs XX frames later. `B9 01` is the same as `A1`; `B9 00` waits 256 frames                                                                                                                                                                              |
| `A2`    | **End.** Puts the rotation back to neutral, then starts the next sequence on the same frame: the queued one, else the base one                                                                                                                                                 |
| `A9`    | Same as `A1`, but recalculates the model from its current pose first. The deaths end with `A9 E6 FF`: the body stays on its last pose for ever |
| `A3`    | This sequence becomes the base one. If another one is queued it starts at once, else the entity is marked as free: it can be interrupted (flag 0x040)                                                                                                                          |
| `A7 XX` | Go to sequence XX. There is no way back: it is a *goto*                                                                                                                                                                                                                        |
| `AC XX` | Put the original model back (after a model swap, weapon included) and the rotation to neutral, then start sequence XX on the same frame. 0 = the next one, as `A2` chooses it                                                                                                  |
| `9A XX` | **Background sequence**: XX runs from its first byte on every frame, before the main one. It should only calculate (keep facing the target, animate a texture...) and end quickly, without playing an animation nor waiting. 0 stops it. Skipped while combat flag 0x08 is set |

![What plays after A2, A7, AC, A3 and 9A]({{site.baseurl}}/assets/animseq/flow_next.jpg)

![The same loop, which turns Raijin 16 times by a little: with A1, one step per frame; with B9 04, one step every 4 frames]({{site.baseurl}}/assets/animseq/op_a1_b9.jpg)

![9A 53: sequence 83 turns Raijin on every frame while his own sequence plays an animation, until 9A 00]({{site.baseurl}}/assets/animseq/op_9a.jpg)

Sequence 83 (0x53) is only `C3 17 C4 60 00 E5 17 A1`: turn a little more.

## Look of the model

| Opcode            | Description                                                                                                                                                                        |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `81 XX`           | Fade out model part XX in 15 frames. It then **stays hidden**, until `E5 0x20` shows it again                                                                                      |
| `A6 XX` + 8 bytes | Throw model part XX away, see [below](#throwing-a-part-away-a6)                                                                                                                    |
| `A8 XX`           | Fade the whole model, see [below](#fading-the-model-a8)                                                                                                                            |
| `94`              | Shadow off, or on again                                                                                                                                                            |
| `9C`              | Keep the model in profile to the camera, wherever the camera goes. Only Cactuar uses it, from its entrance                                                                         |
| `86` / `85`       | `86` hides the selection cursor on this entity (target cursor and turn marker), `85` shows it again. The model stays drawn. Only Ultimecia junctioned with Griever (c0m124) uses them, `86` when he dies              |
| `80 XX`           | Move [dynamic texture](../dynamic-texture-data/) XX on by one step, at its own speed. If it has no other sprite, its area scrolls instead                                          |
| `BD XX YY`        | Show sprite YY of dynamic texture XX                                                                                                                                               |
| `9B XX YY`        | Same, the sprite number is read from [variable](#variables) YY                                                                                                                     |
| `BE XX`           | Eyes open (sprite 0 of dynamic texture 0). XX = 0 stops the idle blink, anything else starts it (eyes closed every 15 to 59 frames)                                                |
| `9F XX .. FF`     | Blink timeline: the eyes start open, and each byte is the frame, counted from the start, at which they close or open again. When the sequence changes, eyes open and idle blink on |

A model part is an object of the [model geometry](../model-geometry/). Parts are also shown and hidden one by one with
[variable 0x20](#showing-and-hiding-parts-e5-0x20).

![Opcode 81 on Raijin's staff: it glows, fades in one second and stays hidden]({{site.baseurl}}/assets/animseq/op_81.jpg)

![Opcode 94 removes the shadow and puts it back; opcode 9C keeps Raijin in profile to the camera]({{site.baseurl}}/assets/animseq/op_94_9c.jpg)

![Opcode 86: no more yellow triangle above Squall and no hand on his target]({{site.baseurl}}/assets/animseq/op_86.jpg)

![The lights under the UFO dim and come back in 9 frames]({{site.baseurl}}/assets/animseq/op_80.jpg)

The UFO runs `80 01` `80 02` on each frame, in its background sequence: the lights under it dim and come back.

![Opcode BD: sprite 0, eyes open, and sprite 1, eyes closed]({{site.baseurl}}/assets/animseq/op_bd.jpg)

![9F 14 28 3C 50 FF on Raijin: eyes open from frame 40, closed from frame 60, open from frame 80]({{site.baseurl}}/assets/animseq/op_9f.jpg)

`9F 14 28 3C 50 FF`: the eyes close at frames 20 and 60, and open at frames 40 and 80.

### Fading the model (A8)

| XX   | Effect                                           | Used by the original game                                  |
|------|--------------------------------------------------|------------------------------------------------------------|
| `01` | Appear: from invisible to normal                 | 217 times, nearly all in the entrances (sequence 8)        |
| `02` | Appear again after `03`                          | 49 times                                                   |
| `03` | Disappear and stay invisible                     | 75 times                                                   |
| `04` | Disappear, fading to black                       | no                                                         |
| `05` | Leave the battle at once                         | once (Tonberry)                                            |
| `06` | Disappear, then leave the battle                 | 149 times, nearly all in the deaths (sequence 3)           |
| `07` | `04`, then leave the battle                      | no                                                         |
| `08` | White flicker                                    | no                                                         |
| `09` | Step back, then hop to its place after 15 frames | by the game itself, on a [covered ally](#covering-an-ally) |
| `0C` | Appear again at an even pace                     | twice (sorceresses)                                        |
| `0D` | Disappear at an even pace, then leave the battle | 4 times (Propagators' deaths)                              |

An invincible entity gets the even-paced version of `01` and `03` by itself (`0A` and `0B`).

![A8 01, A8 03 and A8 02 on Raijin over one second]({{site.baseurl}}/assets/animseq/op_a8.jpg)

### Throwing a part away (A6)

`A6 XX` is followed by four `int16`: the speed on X, Y and Z, then the rotation added on each frame around the X axis
(4096 = a full turn). The part leaves the model where its bone is and flies for 15 frames: it loses 1/8 of its speed per frame,
and gravity adds 100 to Y. It fades meanwhile and **stays hidden** afterwards, like with `81`. Only Mesmerize and Red Giant
lose a part this way.

![Opcode A6 on Raijin's staff: thrown up, then hidden for good]({{site.baseurl}}/assets/animseq/op_a6.jpg)

## Moving

A model has two positions that add up: the **position of the entity** on the stage, moved by `9E`, `95` and `E5 0x2C`, and an
**offset** of the model around it, set by [variables 0x0D to 0x0F](#moving-the-model-0x0d-to-0x0f). Attack runs use the offset.

| Opcode             | Description                                                                                                                                                                                                                                                                                                         |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `9E XX YY`         | Move to the place of entity slot XX in YY frames. That place becomes the original one: `95` does not bring the entity back                                                                                                                                                                                          |
| `95`               | Back to the original position (X and Z). Characters use it at the end of their sequence 22, after covering an ally                                                                                                                                                                                                  |
| `AE X1 X2 X3X4 X5` | **Carry the target**: for X5 frames, the current target sticks to bone X1 of this entity, or midway between bones X1 and X2 (two claws, two jaws). X2 = FF: one bone only. X3X4 = place along the bone, 0 (joint) to 4096 (tip). X1 = FF: the target's own place; X1 + 0x80: held by its base instead of its centre |
| `AD X1 X2X3 X4`    | The same with one bone: `AE X1 FF X2X3 X4`                                                                                                                                                                                                                                                                          |

The target's shadow is hidden while it is carried. When the time is over, the target is back at its own place.

![Opcode 9E with 0A and 1E: Raijin reaches Quistis in 0.7 or 2 seconds]({{site.baseurl}}/assets/animseq/op_9e.jpg)

![Tonberry walks toward Squall with E5 0x2C, 12 units on each frame]({{site.baseurl}}/assets/animseq/var_2c.jpg)

`C3 2C C5 0C E5 2C`, once per frame: Tonberry's slow walk. Only the Tonberries use this variable. A monster comes closer when it grows, as the
party stands on the positive side of Z.

![Opcode AD: Quistis held by Raijin for 45 frames, then back to her place]({{site.baseurl}}/assets/animseq/op_ad.jpg)

## Hits and targets

The game has already computed the attack when the sequence starts: who is hit, for how much, with which status. The sequence
only chooses **when** each thing shows.

| Opcode     | Description                                                                                                                                                                                                                                                                                                      |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `92 XX`    | **Prepare the attack.** Measures the distance to the target (variables 0x10 and 0x11) and its direction (0x1A), and turns the attacker to face it. XX < 7: slot XX becomes the target. XX >= 7: this entity becomes the attacker and keeps the targets of the action. With several targets, their centre is used |
| `B4 ...`   | **Hit effect on the target**: sparks, slash... See [below](#hit-effects-b0-and-b4). Skipped if the attack missed. Also starts the [cover](#covering-an-ally), if there is one                                                                                                                                    |
| `B0 ...`   | Hit effect on the entity itself. Always shown, even on a miss                                                                                                                                                                                                                                                    |
| `BF XX`    | **Make the target flinch**: starts sequence XX of the *target's* file. Does nothing if the attack missed, if the target defends or is invincible, if it covers an ally, or if it is busy. Only the movement: no damage                                                                                           |
| `AA`       | **Apply the result to every target**, all at once: numbers, statuses, death, counter-attack                                                                                                                                                                                                                      |
| `B2`       | Apply the result to the current target, then go to the **next target**                                                                                                                                                                                                                                           |
| `B7`       | Apply the result to the current target, without going to the next one                                                                                                                                                                                                                                            |
| `AF XX`    | Start sequence XX on the target                                                                                                                                                                                                                                                                                  |
| `93 XX YY` | Start sequence YY on another entity. XX < 0x10: its slot. Else: every other entity with this com_id                                                                                                                                                                                                              |

When an attack plays a magic effect (`A5`), the effect applies the results itself: the sequence must not use `AA`.

**Two "current targets".** `B2` moves the one used by `B4`, `B7`, `BF`'s check and variable 0x19. `BF`, `AD`, `AE` and `AF` act on
the entity of variable 0x18, which only `92` changes. To hit several targets one after the other: `B4 .. B2 .. B4 .. B7`, without
`AA`, and check the number of targets first (variable 0x29).

![92 00 turns Raijin toward slot 0, 92 01 toward slot 1]({{site.baseurl}}/assets/animseq/op_92.jpg)

With a slot number, `92` keeps the attacker of the current action: use 7 or more in a sequence started by `93` or `AF`.

![AF 04: Quistis, the target, plays her sequence 4. 93 01 04: Squall, slot 1, plays his]({{site.baseurl}}/assets/animseq/op_93_af.jpg)

![The HP after each B2: Quistis is hit first, Squall 20 frames later]({{site.baseurl}}/assets/animseq/op_b2.jpg)

This is a test: Sand Shake of the Abyss Worm with `B9 14` added after each `B2`. The five original attacks that use `B2` have no pause in their loop: everybody is hit on the same frame.

### Covering an ally

When a party member takes the hit for another one (the *Cover* ability), `B4` or `BF` moves the target to the place of that ally and starts its
sequence 22, while the ally steps back. Sequence 22 ends with `95`, which brings the target back. The damage of a covered hit is halved.

![Cover: Zell goes in front of Squall, takes the hit, then goes back to his place]({{site.baseurl}}/assets/animseq/op_cover.jpg)

### Hit effects (B0 and B4)

First byte: the effect. Second byte: flags that say where it appears and which bytes follow.

| Flag                   | Meaning                                                                                                                                                                |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0x01                   | One more byte: effect parameter 1                                                                                                                                      |
| 0x02                   | One more byte: effect parameter 2 (its bit 7 is set from the camera angle)                                                                                             |
| 0x04                   | One more byte: effect parameter 3                                                                                                                                      |
| 0x08                   | One more byte: the bone where it appears. **Warning**: when `B4` misses, this byte is not skipped and would run as the next opcode. The original game avoids this case |
| 0x10                   | On a random bone                                                                                                                                                       |
| 0x20                   | On the ground, under the bone of 0x08 or 0x10                                                                                                                          |
| 0x40                   | Three more `int16`: its place around the entity (x, y, z)                                                                                                              |
| none of 0x08/0x10/0x40 | On the hit bone of the entity, the one of [variable 0x1D](#bones-of-the-effects-0x1d-and-0x1e)                                                                         |

![The same effect with flags 00, 08, 28 and 40: hit bone, staff, ground under the staff, free place]({{site.baseurl}}/assets/animseq/op_b0_flags.jpg)

## Stage, camera and effects

| Opcode           | Description                                                                                                                                                                                                                                     |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `A5 XX`          | Start the magic, GF or limit effect of the action. 00 = character or boss magic, 01 = GF, 02 = limit break, 03 = limit break finisher, 04 = monster magic, 05 = like 04. 01 is forced for the summons played like a spell (abilities 15 and 70) |
| `84 XX`          | The battle stage turns black at once, then comes back in XX frames. The models stay lit. Used by the characters (their sequence 25)                                                                                                             |
| `83 XX`          | Command for the battle stage. 0 = read its geometry, 1 = its textures, 2 = start its camera and tasks, others = own to the stage. The original game only uses 0x64 to 0x67, in the final fight (stage 142): 0x64 changes the colours, shakes the picture and makes the sky turn faster, 0x65 stops it; 0x66 adds a trail, with an even faster sky, 0x67 stops it. This is read in the code: a test on Ultimecia junctioned with Griever showed no difference                                                  |
| `96 X1 X2 X3`    | Shake the camera up and down for X3 frames, from strength X1 to strength X2 (Ifrit: `96 64 00 05`)                                                                                                                                              |
| `99 XX YY .. FF` | Footsteps of bone XX: a puff of dust and a sound. Each byte is one step: bits 0-5 = frames to wait, bit 6 = no dust, bit 7 = no sound                                                                                                           |
| `B1 XX YY .. FF` | The same with another sound                                                                                                                                                                                                                     |

![A5 00: Fire. A5 01: Brothers. A5 02: Renzokuken]({{site.baseurl}}/assets/animseq/op_a5.jpg)

![Opcode 84 with 0A and 1E: the stage is back after 0.7 or 2 seconds]({{site.baseurl}}/assets/animseq/op_84.jpg)

![Opcode 96: the whole picture jumps up, then down two frames later; the red line stays in place]({{site.baseurl}}/assets/animseq/op_96.jpg)

The red line does not move: the picture jumps above and below it. With `96 00 C8 1E` the jumps grow from nothing to strength 200 in 30 frames.

![Opcodes 99 and B1: a puff of dust under each of Raijin's feet]({{site.baseurl}}/assets/animseq/op_99.jpg)

| Footstep of Raijin | Sound                                                                                    |
|--------------------|------------------------------------------------------------------------------------------|
| `99`               | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_99.mp3"></audio> |
| `B1`               | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b1.mp3"></audio> |

## Sounds and texts

| Opcode          | Description                                                                                                         |
|-----------------|---------------------------------------------------------------------------------------------------------------------|
| `B5 X1 X2 (X3)` | Sound X1 (0 to 6) of this entity, from the [battle actor sound table](../../battle-actor-sounds/). `B6` is the same |
| `B8 X1 X2 (X3)` | Sound X1 of the general [audio list]({{site.baseurl}}/technical-reference/miscellaneous/audio-audiodataudiofmt/)    |
| `97 X1 X2 (X3)` | Like `B5`, but plays the miss sound (31) instead when the attack missed                                             |
| `98 X1 X2 (X3)` | Like `B8`, but plays the miss sound (31) instead when the attack missed                                             |
| `BB`            | Print the name of the attack, if there is one to print                                                              |
| `91 XX YY`      | Print text XX of the monster for YY frames                                                                          |

![BB prints the name of the attack at the top of the screen: Sand Shake]({{site.baseurl}}/assets/animseq/op_bb.jpg)

![Opcode 91 03 2D: the text window over the battle]({{site.baseurl}}/assets/animseq/op_91.jpg)

X2 is made of flags. The sound comes from the side of the screen where its source is:

| X2   | Meaning                                                 |
|------|---------------------------------------------------------|
| 0x01 | The source is the target. Without it, the entity itself |
| 0x04 | Centred, no source                                      |
| 0x02 | One more byte X3: the sound channels it may use         |

### Listen

Recorded in the game, without the music. Sound 2 is the bite of the Bite Bug; use headphones to hear the sides.

| Bytes      | What                                               | Sound                                                                                           |
|------------|----------------------------------------------------|-------------------------------------------------------------------------------------------------|
| `B5 02 00` | From its own side: a monster is louder on the left | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b5_own.mp3"></audio>    |
| `B5 02 01` | From the target's side: louder on the right        | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b5_target.mp3"></audio> |
| `B5 02 04` | Centred. `B6 02 04` is the same                    | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b5_centre.mp3"></audio> |
| `B8 0D 04` | General sound 13, heard in many deaths             | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b8_0d.mp3"></audio>     |
| `B8 11 04` | General sound 17, a common hit                     | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_b8_11.mp3"></audio>     |
| `97 02 04` | The attack hits: the bite                          | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_97_hit.mp3"></audio>    |
| `97 02 04` | The attack misses: the miss sound instead          | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_97_miss.mp3"></audio>   |
| `98 11 04` | The attack hits: general sound 17                  | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_98_hit.mp3"></audio>    |
| `98 11 04` | The attack misses: the miss sound instead          | <audio controls preload="none" src="{{site.baseurl}}/assets/animseq/snd_98_miss.mp3"></audio>   |

## Other opcodes

| Opcode        | Description                                                                                                                                                                                                                                                                            |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `90 XX`       | Link this entity to another one, see [Multi-part monsters](#multi-part-monsters-opcode-90)                                                                                                                                                                                             |
| `AB XX .. A1` | **Renzokuken and gunblade attacks.** Reads the opcodes that follow, up to `A1`, without running them, and adds the lengths of their animations: that gives the moments of the R1 trigger. `A0` separates two windows. XX = 1 shows the trigger bar. The same opcodes then run normally |
| `9D`          | Mark this entity as dead and not targetable in the battle data                                                                                                                                                                                                                         |
| `82`          | Set combat flag 0x40. Nothing was found that reads it                                                                                                                                                                                                                                  |
| `BC XX`       | Nothing                                                                                                                                                                                                                                                                                |

![Opcode AB with 01: the trigger bar of Renzokuken, empty, with a window coming, then hit in time]({{site.baseurl}}/assets/animseq/op_ab.jpg)

Renzokuken uses `AB 01`, from its own files. The normal attacks of Squall and Seifer use `AB 00`: the same windows, without the bar.

## Calculations

A sequence has one **current value**. `C0` to `E3` change it, the jumps test it, and `E5` writes it to a variable.

The opcode says both what to do (rows) and what kind of parameter follows (columns):

|           | 2 bytes, signed | 1 byte, signed | 1 byte, unsigned | [variable](#variables) |
|-----------|-----------------|----------------|------------------|------------------------|
| value =   | `C0`            | `C1`           | `C2`             | `C3`                   |
| value +=  | `C4`            | `C5`           | `C6`             | `C7`                   |
| value -=  | `C8`            | `C9`           | `CA`             | `CB`                   |
| value \*= | `CC`            | `CD`           | `CE`             | `CF`                   |
| value /=  | `D0`            | `D1`           | `D2`             | `D3`                   |
| value &=  | `D4`            | `D5`           | `D6`             | `D7`                   |
| value \|= | `D8`            | `D9`           | `DA`             | `DB`                   |
| value ^=  | `DC`            | `DD`           | `DE`             | `DF`                   |
| value %=  | `E0`            | `E1`           | `E2`             | `E3`                   |

`C1 FE E5 20` = value -2, written to variable 0x20. `C3 0F C5 64 E5 0F` = variable 0x0F + 100.

**Never use `E4`.** It was meant to put the value to 0, but it never moves on to the next byte: the game hangs. Use `C1 00`.

### Jumps

The jump is counted from the jump opcode itself: `E6 FF` goes 1 byte back. If the condition is false, the sequence goes on after the
parameter.

| Condition  | 1 byte jump | 2 bytes jump |
|------------|-------------|--------------|
| always     | `E6`        | `ED`         |
| value > 0  | `E7`        | `EE`         |
| value >= 0 | `E8`        | `EF`         |
| value == 0 | `E9`        | `F0`         |
| value != 0 | `EA`        | `F1`         |
| value <= 0 | `EB`        | `F2`         |
| value < 0  | `EC`        | `F3`         |

![A loop: E7 F9 jumps 7 bytes back while the counter is above 0. A condition: EA 04 jumps over AC 00 when the value is not 0]({{site.baseurl}}/assets/animseq/flow_jumps.jpg)

## Variables

Read them with `C3` (and `C7`, `CB`... the last column of the table above), write them with `E5`. A variable that cannot be read gives 0.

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
| 0x14 - 0x16 | Offset of the weapon on X, Y, Z. See [below](#moving-the-weapon-0x14-to-0x16). 0 without weapon                                                                                          | same                                                                                           |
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

On each frame, 0x12 receives an angle that grows from 0 to 2048 (half a turn). The sine read back goes from 0 to 4096 and back to 0:
multiplied by the height and divided by 4096, it goes to 0x0E.

### Moving the weapon (0x14 to 0x16)

![Squall's gunblade moved to each side with 0x14, up and down with 0x15]({{site.baseurl}}/assets/animseq/var_14_16.jpg)

The weapon leaves the hand and keeps following it at that distance: add to the value read rather than replace it. The original
sequences never do it. Not in the picture: 0x16, forward and backward.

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

## Multi-part monsters (opcode 90)

`90 XX` links the entity to another one: XX < 3 breaks the whole chain, 3 to 0x0F = a slot, 0x10 and above = the loaded monster with this
com_id. Two effects: a sequence started on one of them starts **with the same number on every part**, and every part takes the position and
the direction of the first one.

![With opcode 90 the gunblade follows Seifer's moves; without it, it stays where it was]({{site.baseurl}}/assets/animseq/op_90.jpg)

The second line is a test with `90` removed from both files.

Some monsters are drawn as several monsters of the same encounter, tied together by opcode `90`.
Seifer is one: his files (c0m085-c0m087, c0m128) hold his body only, the same mesh as his character
file `d6c014`. His gunblade is a separate monster named **Gunblade** (c0m082, or c0m142 with c0m087),
placed at the same position in the encounter and not targetable. Monsters never get a weapon
file: only characters do.

| What                     | How the game does it                                                                                                                                                                                                                                                                            |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The link                 | `90 XX` puts the entity in a circular chain. Seifer links himself to slot 4 (the Gunblade's encounter slot 1), the Gunblade links itself to slot 3                                                                                                                                              |
| Sequences                | The game starts a sequence on the whole chain: each part starts **its own** sequence with the same index. A part plays the animations of its sequence N, not the head's animation numbers (c0m087's sequence 0 plays anim 0, its Gunblade c0m142's sequence 0 plays anim 13)                    |
| Position and orientation | on each frame, each part copies the position, direction and size of the chain head, the lowest slot                                                                                                                                                                                             |
| Pose                     | each part poses its own skeleton with its own animation, its own skeleton scale (skeleton header +2) and its own root track. The Gunblade's scale is 195 for Seifer's 188, and its root track is stored divided by the same ratio, so it lands exactly where `d6w033` lands on character Seifer |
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

## An example of each opcode

All of them come from the original files. The number after the name is the sequence.

| Bytes                                         | From                   | What it does there                                                                                       |
|-----------------------------------------------|------------------------|----------------------------------------------------------------------------------------------------------|
| `06`                                          | GIM52A, 11             | Play animation 06 and wait for its end                                                                   |
| `80 02`                                       | PuPu, 4                | In a loop, once per frame: dynamic texture 2 moves during 22 frames                                      |
| `82`                                          | Abadon (c0m103), 8     | In its entrance                                                                                          |
| `83 64`                                       | Griever (c0m122), 18             | Final fight: start the colour effect of its stage                                                                   |
| `84 0A`                                       | Squall, 25             | The stage comes back from black in 10 frames                                                             |
| `85` `22` `A7 01`                             | Ultimecia (c0m124), 26   | Cursor shown again, play animation 22, then go to sequence 1                                             |
| `90 04`                                       | Seifer (c0m085), 8     | In his entrance: tied to slot 4, his gunblade                                                            |
| `91 02 1E`                                    | Ifrit, 13              | Print his text 2 for 30 frames (2 s)                                                                     |
| `92 FF`                                       | Lefty, 17              | Started by Vysage: Lefty becomes the attacker                                                            |
| `93 37 11` `93 38 11`                         | Vysage, 14             | Start sequence 17 on Lefty (com_id 0x37) and on Righty (0x38)                                            |
| `94` `A8 01`                                  | NORG Pod, 8            | Entrance: no shadow, then appear                                                                         |
| `95` `A2`                                     | Squall, 22             | After covering an ally: back to his place, end                                                           |
| `96 64 00 05`                                 | Ifrit, 12              | Shake the camera from strength 100 to 0 in 5 frames                                                      |
| `97 02 01`                                    | GIM52A, 14             | His sound 2 from the target's side, or the miss sound                                                    |
| `98 11 01`                                    | Thrustaevis, 12        | General sound 17 from the target's side, or the miss sound                                               |
| `99 15 21 FF`                                 | Base Leader, 12        | One step of bone 21, 33 frames later: dust and sound                                                     |
| `9A 0C`                                       | PuPu, 8                | From its entrance on, sequence 12 runs behind every other one: it moves its textures                     |
| `9B 03 00`                                    | Right Orb, 14          | Dynamic texture 3 shows the sprite whose number is in variable 0; the loop adds 1 to it on each frame    |
| `9C`                                          | Cactuar, 8             | First byte of its entrance: always seen in profile                                                       |
| `9D` `A3`                                     | PuPu, 3                | In its death: marked as dead, and this sequence becomes the base one                                     |
| `9E 04 18`                                    | Granaldo, 13           | Go to slot 4, a Raldo, in 24 frames                                                                      |
| `9F 14 1B FF`                                 | Squall, 11             | He casts a spell with his eyes closed from frame 20 to frame 27                                          |
| `A0 10` `B9 13`                               | Abyss Worm, 14         | Play animation 10, and go on 19 frames later while it plays                                              |
| `A3` `00` `E6 FF`                             | GIM52A, 1              | A whole idle: this is the base sequence, play animation 00 for ever                                      |
| `A5 04`                                       | GIM52A, 11             | Start the magic effect of a monster                                                                      |
| `A6 07` `00 00 E0 FC` `F4 01 00 FD`           | Mesmerize, 12          | Throw part 7 away: speed 0, -800, 500, rotation -768 per frame                                           |
| `A7 02`                                       | Mesmerize, 12          | Go to sequence 2, its weakened idle                                                                      |
| `A8 06` `A9` `E6 FF`                          | GIM52A, 3              | End of a death: disappear and leave the battle, holding the last pose for ever                           |
| `AA`                                          | GIM52A, 14             | Apply the damage, right after the hit effect                                                             |
| `AB 00` `1C 1D 21 22` `A0 23` `1E 1F 20` `A1` | Seifer (party), 25     | Two trigger windows: animations 1C, 1D, 21, 22, then 23, 1E, 1F, 20                                      |
| `AC 00`                                       | Squall, 8              | In his entrance when the party strikes first (variable 0x22 = 1): original model, then the next sequence |
| `AD 2B 00 00 1A`                              | Death Claw, 15         | The target sticks to bone 43 for 26 frames                                                               |
| `AE 14 13 00 08 25`                           | Wendigo, 14            | The target is held between bones 20 and 19, at half their length, for 37 frames                          |
| `AF 04`                                       | X-ATM092, 14           | The target plays its own sequence 4 (hit)                                                                |
| `B0 03 28 1B`                                 | Mesmerize, 13          | Effect 3 on the ground under its bone 27                                                                 |
| `B1 16 1F 23 FF`                              | Base Leader, 12        | Two steps of bone 22 with the other sound: after 31 frames, then 35 frames later                         |
| `B4 18 00` `B2`                               | Abyss Worm, 14         | In a loop, once per target (variable 0x29): effect 18 and damage, then the next target                   |
| `B4 19 00`                                    | GIM52A, 14             | Effect 19 on the hit bone of the target                                                                  |
| `B5 00 06 02`                                 | GIM52A, 8              | In its entrance: sound 0 of the entity, centred. Half of the monsters do it                              |
| `B6 04 00`                                    | Mesmerize, 12          | Its sound 4, from its own side                                                                           |
| `B8 0D 02 08`                                 | GIM52A, 3              | In its death: general sound 13, from the side of the monster                                             |
| `BA`                                          | Blobra, 8              | In a loop: skip a random number of frames, see [below](#pieces-found-everywhere)                         |
| `BB`                                          | Nearly all attacks     | Name of the attack at the top of the screen                                                              |
| `BE 00` `BD 00 00`                            | Ultimecia (c0m121), 13 | Stop blinking, eyes open while she attacks                                                               |
| `BF 04`                                       | Bite Bug               | See its [attack](#example-the-attack-of-the-bite-bug)                                                    |

### And of the variables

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

The original game never uses 0x05, 0x06, 0x13 to 0x16, 0x1A, 0x1B, 0x28, 0x30, 0x31, 0x36, nor 0x78 to 0x7D.

### Pieces found everywhere

**Do something N times, once per frame.** 0x7F counts down; the last byte jumps back to the start of the loop.

`C1 0F E5 7F` `...` `A1` `C3 7F C5 FF E5 7F` `E7 XX`

**Compare a variable with a number.** The value becomes N - variable: `EA` jumps when they are different, `E9` when they are equal.

`C3 VV E5 7F` `C1 NN CB 7F` `EA XX`

**Start the idle at a random frame**, here 0 to 29, so that two identical monsters do not move together. About half of the monsters do it,
in their idle (sequence 1) or at the end of their entrance (8).

`C3 0C E1 1E E5 7F` `BA` `C3 7F C5 FF E5 7F` `E7 F9`

**Wait for the magic effect** (flag 0x10), then clear the flag. The next opcode, `C3 08 D9 20 E5 08`, lets the effect go on.

`C3 08 D5 10 E5 7F` `C1 00 CB 7F` `E9 0C` `C3 08 DD 10 E5 08` `E6 07` `E6 02` `A1` `E6 E7`

## Example: the attack of the Bite Bug

Its normal attack: it flies to the target, bites three times and flies back.

![The Bite Bug flies to Squall, bites him, the damage shows, and it flies back]({{site.baseurl}}/assets/animseq/ex_bite_bug.jpg)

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
