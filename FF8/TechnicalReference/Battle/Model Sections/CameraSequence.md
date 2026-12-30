---
title: Camera sequence
layout: default
parent: Model file sections
permalink: /technical-reference/battle/model-sections/camera-sequence/
nav_order: 6
author: HobbitDur
---

1. TOC
{:toc}

The camera of a battle is made of two things:

- the **[shots](#the-shots)**: where the camera is, what it looks at, for how long. They move the camera;
- the **[script](#the-script)**: a small byte-code that chooses which shots are played, and when.

## Which files have one

| Where                                                             | Script | Shots | Started by                                |
|-------------------------------------------------------------------|--------|-------|-------------------------------------------|
| [Battle stages](../../battle-stage-x/#camera-data) (`a0stgXXX.x`) | Yes    | Yes   | The start of the battle (`BS_CameraInit`) |
| Attack effects: 221 in `FF8_EN.exe`, others in their own files    | Yes    | Yes   | The effect, when it begins                |
| [`r0win.dat`](../../victory-sequence-r0windat/) section 2         | Yes    | Yes   | The victory                               |
| Monsters, section 6                                               | **No** | Yes   | The game itself, see below                |
| Characters (`dXcXXX.dat`), section 5                              | **No** | Yes   | The game itself, see below                |

Monster and character files only have a **list of camera shots**: 1 set for most monsters, 2 for characters. The game's code chooses which one is played, see
[who plays which shot](#who-plays-which-shot). Among the monsters, 133 files have shots and 66 have none.

## File layout

When there is a script, the data starts with this header. Without a script, it starts directly with the [list of shots](#list-of-shots).

| Offset | Length | Description                                          |
|--------|--------|------------------------------------------------------|
| 0      | uint16 | Number of pointers, always 2. Not read               |
| 2      | uint16 | Position of the script, from the start of the header |
| 4      | uint16 | Position of the shots, from the start of the header  |
| 6      | uint16 | Size of the whole. Not read                          |

### List of shots

| Offset | Length      | Description                                      |
|--------|-------------|--------------------------------------------------|
| 0      | uint16      | Number of sets                                   |
| 2      | uint16 each | Position of each set, from the start of the list |
| then   | uint16      | Size of the list                                 |

Each set starts with 8 int16, one for each shot: its position from the start of the set, divided by 2. A shot that starts with `FF FF` is empty. Several empty
shots can share the same `FF FF`.

### Shot numbers

In a shot number, the first hexadecimal digit is the **set** and the second one the **shot** in this set (0 to 7): `13` is shot 3 of set 1. If the set does not
exist, or if the shot is empty, nothing plays.

## The script

The script uses the same byte-code as the [animation sequences](../animation-sequences/): same [calculations and jumps](../animation-sequences/#calculations), with
its own opcodes and variables.

This is the script of **every** battle stage. It plays the opening of the battle:

| Bytes                           | Meaning                                                              |
|---------------------------------|----------------------------------------------------------------------|
| `05 00`                         | Play the shot whose number is in variable 0, chosen by the encounter |
| `C3 10` `E5 7F` `C1 00` `CB 7F` | value = 0 - variable 0x10 (0x10 = a shot is playing)                 |
| `EA 06`                         | A shot is playing: skip the next 2 lines                             |
| `E6 07`                         | No shot: go to `03`                                                  |
| `E6 02`                         | (does nothing)                                                       |
| `01` `E6 F1`                    | Wait for the next frame, then test again                             |
| `03`                            | The view reached is the one of the battle                            |
| `02`                            | End                                                                  |

### How a script runs

- The script runs until `01` (goes on at the next frame) or `02` (ends for good).
- `00` and `05` **start** a shot and go on at once. To wait for its end, test [variable 0x10](#variables).
- **Two shots at most** can run at the same time, the last one started is on screen. A third one is ignored: wait for the end of a shot before starting
  another.
- When a shot is over, the camera stays where it is, until another shot or a return to the battle's view.
- The **return view** is the one the battle rests on between the actions. `03` saves it, `04` and `08` go back to it. A shot can also save it by itself:
  see the [speed curve](#shot-curve) 15.
- While the player is choosing a target on the models, the battle goes back to the return view, unless [flag 0x8000](#op-06) is set.

### List of the opcodes

| Opcode                | What for                                        |
|-----------------------|-------------------------------------------------|
| [`00`](#op-00)        | Play a shot                                     |
| [`01`](#op-01)        | Wait for the next frame                         |
| [`02`](#op-02)        | End of the script                               |
| [`03`](#op-03)        | Save the return view                            |
| [`04`](#op-04)        | Glide back to the return view                   |
| [`05`](#op-05)        | Play the shot of a variable                     |
| [`06`](#op-06)        | Keep the shot while the player chooses a target |
| [`07`](#op-07)        | Undo 06                                         |
| [`08`](#op-08)        | Back to the return view at once                 |
| [`09`](#op-09)        | Nothing                                         |
| [`0A` - `BF`](#op-0a) | Back at once, then end                          |
| [`C0` - `F3`](#op-c0) | Calculations and jumps                          |

The original scripts never use `04`, `07`, `09`, nor `0A` to `BF`.

#### `00 <shot>`: play a shot
{: #op-00 .no_toc }

Start a shot and go on at once. Also sets flag 0x8000, unless the attacker's opening shot was allowed. See [shot numbers](#shot-numbers).

| Parameter | Meaning                                                                  |
|-----------|--------------------------------------------------------------------------|
| `shot`    | Shot number: first digit = set, second digit = shot in this set (0 to 7) |

![Three shots of set 0 on the same stage: start, after 2 seconds, end]({{site.baseurl}}/assets/animseq/cam_shots.jpg)

<video controls muted loop playsinline preload="none" width="924" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_cam_shots.jpg" src="{{site.baseurl}}/assets/animseq/vid_cam_shots.mp4"></video>

Used by 69 effects.

#### `01`: wait for the next frame
{: #op-01 .no_toc }

Stop for this frame, go on at the next opcode on the next one. The script of the stages waits this way for the end of a shot: `01` `E6 F1`.

Used by the stages and 2 effects.

#### `02`: end of the script
{: #op-02 .no_toc }

The script ends for good. The shot goes on until its own end.

Used by all the scripts.

#### `03`: save the return view
{: #op-03 .no_toc }

The current view becomes the return view, the one the battle rests on between the actions. Clears flag 0x8000.

Used by the stages, after their opening shot, and 2 effects.

#### `04 <frames>`: glide back to the return view
{: #op-04 .no_toc }

Go back to the return view, fast at first and slower at the end.

| Parameter | Meaning                         |
|-----------|---------------------------------|
| `frames`  | Number of frames, 15 per second |

![Back to the return view: at once with 08, in 10 or 30 frames with 04, and 04 during a shot]({{site.baseurl}}/assets/animseq/cam_return.jpg)

<video controls muted loop playsinline preload="none" width="896" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_cam_04.jpg" src="{{site.baseurl}}/assets/animseq/vid_cam_04.mp4"></video>

**Wait for the end of the shot before `04`.** If the shot is still running, the camera glides to the return view, then jumps back to the shot (last row).

#### `05 <variable>`: play the shot of a variable
{: #op-05 .no_toc }

Like `00`, but the shot number is read from a [variable](#variables).

| Parameter  | Meaning                                           |
|------------|---------------------------------------------------|
| `variable` | Number of the variable that holds the shot number |

**Example** (Laser Eye and 9 other effects): `05 15` `02`. The shot follows the [size of the target](#size-of-the-target).

![Laser Eye on five monsters: the shot changes with their size]({{site.baseurl}}/assets/animseq/cam_size.jpg)

Used by the stages and 152 effects.

#### `06`: keep the shot while the player chooses a target
{: #op-06 .no_toc }

Set flag 0x8000. When a player opens the target cursor during an effect, the shot stays on screen and the targets show as a list of names. Without the flag, the battle cuts back to the return view and the target is chosen on the models.

![Quistis opens her target cursor during Fire: with 06 the shot stays, with 07 the view goes back]({{site.baseurl}}/assets/animseq/op_cam_06_07.jpg)

At the end of the effect, the camera goes back to the return view in both cases, as soon as one shot was played.

Only the flag changes: nothing moves at that moment. Used by 3 effects.

#### `07`: undo 06
{: #op-07 .no_toc }

Clear flag 0x8000.

Only the flag changes.

#### `08`: back to the return view at once
{: #op-08 .no_toc }

Stops the shot and goes back to the return view at once: it works at any time. See the first row of the picture of `04`.

<video controls muted loop playsinline preload="none" width="480" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_cam_08.jpg" src="{{site.baseurl}}/assets/animseq/vid_cam_08.mp4"></video>

Used by 62 effects, for example for Double and Triple.

#### `09 <byte>`: nothing
{: #op-09 .no_toc }

| Parameter | Meaning            |
|-----------|--------------------|
| `byte`    | Any byte, not used |

This byte is skipped, and the next opcode runs on the same frame.

#### `0A` to `BF`: back at once, then end
{: #op-0a .no_toc }

Like `08` then `02`: they all run the same code.

![Shot 1 plays, stays at its end, and 0A brings the return view back at once]({{site.baseurl}}/assets/animseq/cam_0a.jpg)

#### `C0` to `F3`: calculations and jumps
{: #op-c0 .no_toc }

The same as in the animation sequences: [calculations](../animation-sequences/#calculations), [jumps](../animation-sequences/#jumps) and `E5` to write a [variable](#variables). `E4` hangs the game.

### Variables

`C3 <variable>` reads a variable, `E5 <variable>` writes it. A dash means that writing does nothing.

| Variable     | Reading (`C3`)                                                                                                                        | Writing (`E5`) |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------|----------------|
| `00`         | At the start: [see below](#variable-0)                                                                                                | Free           |
| `01`         | At the start of a limit break: 1 if its ability id is 0xFFFE, else 0. Otherwise what the last script left there                       | Free           |
| `02` to `07` | What the last script left there                                                                                                       | Free           |
| `10`         | Shots playing: bit N = shot N of its set. 0 = no shot                                                                                 | Same           |
| `11`         | Random number                                                                                                                         | -              |
| `13`         | Number of party members alive                                                                                                         | -              |
| `15`         | [Size class of the target](#size-of-the-target)                                                                                       | -              |
| `16`         | State of the target: bit 0 = weak (low HP, and for a character poison, sleep or curse), bit 1 = dead. Bit 0 is always 0 for a monster | -              |
| `17`         | Number of casts of the action, minus 1: 1 for Double, 2 for Triple                                                                    | -              |
| `18`         | Slot of the attacker (0 to 2 = party, 3 and more = monsters)                                                                          | -              |
| `19`         | Slot of the target                                                                                                                    | -              |
| `1A`         | Number of targets                                                                                                                     | -              |
| `1B`         | Number of party members without any status                                                                                            | -              |
| `1C` to `22` | Random number from 0 to 1 (`1C`), 0 to 2 (`1D`)... 0 to 7 (`22`)                                                                      | -              |
| `23`         | Shot for the current stage of the "Sorceress" fight (effect 209)                                                                      | -              |
| `78` to `FF` | Temporary values                                                                                                                      | Same           |

**Temporary values:** the original scripts only use `7F`, `FD`, `FE` and `FF`. `7F` does not survive a `01`, the drawing of the shadows uses the same
memory. `A7` to `B5` share theirs with the loading of the battle's files: writing there can crash the game.

#### Variable 0

| Script        | Value at the start                                                                                                            |
|---------------|-------------------------------------------------------------------------------------------------------------------------------|
| Battle stage  | The opening shot of the encounter: one of [the two in scene.out](../../battle-structure-sceneout/#camera-data), at random     |
| Attack effect | The shot of the attacker that has just played: 0 to 5 for a character, 8 for the magic of a monster, **-1 if there was none** |

Most effects start by testing it: with -1, they end at once and the camera does not move. This is why the camera of the same spell does not play every
time.

#### Size of the target

Variable 0x15 comes from the [camera category](../information-stats/#byte-246-camera-category) of the monster:

| Value | Category | Examples                                         |
|-------|----------|--------------------------------------------------|
| 0     | 3        | Bite Bug, Gesper, soldiers. Also every character |
| 1     | 2        | Grat, T-Rexaur, Ifrit                            |
| 2     | 1        | Iron Giant, Elnoyle, Bahamut                     |
| 3     | 0        | Blue Dragon, Malboro, Behemoth, Ultima Weapon    |
| 4     | 4        | Caterchipillar, Cactuar, Tonberry: low monsters  |
| 5     | 8        | *no monster*                                     |

The shots of an effect are stored in this order, so that a script only has to add this variable to a shot number. An animation sequence can change it with
[`E5 2B`](../animation-sequences/#variables). The shortest example is `05 15` `02`, used by 10 effects such as Laser Eye: shot 0 for a small target, shot 3
for a huge one.

![Laser Eye on five monsters: the shot changes with their size]({{site.baseurl}}/assets/animseq/cam_size.jpg)

### Example: the script of most spells

59 effects, such as Cure, Fire and Meteor, share the same script of 314 bytes:

1. The attacker had no opening shot (variable 0 = -1): end, the camera does not move.
2. The attack has several actions, Double or Triple (variable 0x17 is not 0): back to the return view (`08`), end.
3. Otherwise, choose a shot in the table below, put it in variable 1, then `05 01` `02`.

| Target               | Situation                                | Shot                                  |
|----------------------|------------------------------------------|---------------------------------------|
| Party member         | In good health                           | `20` or `24`                          |
| Party member         | Weak or dead                             | `14`                                  |
| Monster              | 1 time in 8                              | `17`                                  |
| Monster, size 4      | Any attacker                             | `15` or `16`                          |
| Monster, size 5      | Any attacker                             | `17`                                  |
| Monster, size 0 to 3 | The attacker is a monster                | `20` or `24`, + size                  |
| Monster, size 0 to 3 | The attacker is a character, 1 time in 2 | `20` or `24`, + size                  |
| Monster, size 0 to 3 | The attacker is a character, 1 time in 2 | `00`, `04` or `10`, + size, see below |

In the last case, the shot follows the one of the character, so that both fit together: `00` after shot 0 or 1 (variable 0), `04` after 2 or 3, `10` after
4 or 5.

To change the camera of a spell without touching its script, replace the shots at these numbers.

## The shots

A shot is a chain of **blocks**, played one after the other until `FF FF`. A block is one movement: some settings, then the positions the camera goes through.

### List of the settings

| Setting                       | What for                                                               |
|-------------------------------|------------------------------------------------------------------------|
| [Control word](#shot-control) | Says which settings follow                                             |
| [Zoom](#shot-zoom)            | Zoom at the start and at the end                                       |
| [Roll](#shot-roll)            | Tilt at the start and at the end                                       |
| [Speed curve](#shot-curve)    | Even, or slower at one end                                             |
| [Positions](#shot-positions)  | Where the camera is and what it looks at, 1 to 32 times                |
| [Position mode](#shot-mode)   | What a position is relative to: the stage, the attacker, the target... |
| [Follow or not](#shot-follow) | Whether the camera moves with the model                                |

A block is stored in this order:

| Length          | Description                                              |
|-----------------|----------------------------------------------------------|
| uint16          | [Control word](#shot-control). `FF FF` = end of the shot |
| 0, 1 or 2 int16 | [Zoom](#shot-zoom)                                       |
| 0, 1 or 2 int16 | [Roll](#shot-roll)                                       |
| 18 bytes each   | [Positions](#shot-positions)                             |
| uint16          | `FF FF`: end of the block                                |

**Example** (Bite Bug, c0m028, first block of shot `01`):

| Bytes                           | Meaning                                                                                    |
|---------------------------------|--------------------------------------------------------------------------------------------|
| `C1 03`                         | Control word 0x03C1: even speed, does not follow the model, 2 values of zoom and 2 of roll |
| `00 02` `00 02`                 | Zoom: 512 to 512                                                                           |
| `00 00` `00 00`                 | Roll: 0 to 0                                                                               |
| `04 00`                         | This position lasts 4 frames                                                               |
| `90 00` `87 F6` `48 04` `87 ED` | Camera: mode `90`, X -2425, height 1096, Z -4729                                           |
| `90 00` `00 00` `00 00` `00 00` | Looks at: mode `90`, 0, 0, 0 = the point of the Bite Bug that is hit                       |
| `FF FF`                         | End of the block                                                                           |

### Control word
{: #shot-control .no_toc }

| Bits    | Mask   | Meaning                                                                                                            |
|---------|--------|--------------------------------------------------------------------------------------------------------------------|
| 0       | 0x0001 | 1 = the positions are worked out once, at the start of the block. 0 = the camera [follows](#shot-follow) the model |
| 1 to 5  | 0x003E | [Speed curve](#shot-curve), signed: -16 to 15                                                                      |
| 6 and 7 | 0x00C0 | [Zoom](#shot-zoom): 0 = keep the current one, 1 = 512, 2 = one value follows, 3 = two values follow                |
| 8 and 9 | 0x0300 | [Roll](#shot-roll): 0 = keep the current one, 1 = none, 2 = one value follows, 3 = two values follow               |

All the original shots use 3 for the zoom and for the roll: their control word is 0x03C0 plus the curve and bit 0.

### Zoom
{: #shot-zoom .no_toc }

Distance between the eye and the screen: a bigger value zooms in. 512 is the normal view, 128 and 1360 are the extremes of the original shots.

![The same place with a zoom of 256, 512 and 1024]({{site.baseurl}}/assets/animseq/shot_zoom.jpg)

The zoom goes from the first value to the second one at an even speed, during the whole block. The speed curve does not change it.

**Example** (Squall, d0c000, shot `16`): `FF 03` `00 02` `E0 00`. The zoom goes from 512 to 224: the camera seems to move away.

### Roll
{: #shot-roll .no_toc }

Tilts the picture, to the left when positive. 4096 is a full turn, so 1024 is a quarter. Like the zoom, it changes at an even speed during the whole block.

![The same place with a roll of -256, 0, 256 and 512]({{site.baseurl}}/assets/animseq/shot_roll.jpg)

<video controls muted loop playsinline preload="none" width="468" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_shot_roll.jpg" src="{{site.baseurl}}/assets/animseq/vid_shot_roll.mp4"></video>

**Example** (c0m061, shot `01`): `C1 03` `60 01` `60 01` `00 00` `50 01`. The roll goes from 0 to 336, about 30 degrees.

### Speed curve
{: #shot-curve .no_toc }

How the camera moves between the positions.

| Value       | Movement                                                                                                                  |
|-------------|---------------------------------------------------------------------------------------------------------------------------|
| 0           | Even speed                                                                                                                |
| 1 and more  | Fast at first, slower at the end. A bigger number = a stronger effect                                                     |
| -1 and less | Slow at first, faster at the end                                                                                          |
| 15          | The block also saves its view as the [return view](#how-a-script-runs). Used on a block of 0 frames, at the end of a shot |

![The same movement of 3 seconds with 5 curves, at the start, at 1/4, 1/2 and 3/4, and at the end]({{site.baseurl}}/assets/animseq/shot_curve.jpg)

<video controls muted loop playsinline preload="none" width="900" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_shot_curve.jpg" src="{{site.baseurl}}/assets/animseq/vid_shot_curve.mp4"></video>

Nine blocks out of ten use 0. The others are mostly -2, 2, -1 and 1.

**Example** (Vysage's hand Lefty, c0m039, shot `00`): `FD 03`. Bits 1 to 5 are 30, so the curve is -2.

### Positions
{: #shot-positions .no_toc }

| Offset | Length | Description                                                                                         |
|--------|--------|-----------------------------------------------------------------------------------------------------|
| 0      | uint16 | Duration in frames, 15 per second: time to reach the next position. For the last one, time it stays |
| 2      | uint8  | [Position mode](#shot-mode) of the camera                                                           |
| 3      | uint8  | Not used                                                                                            |
| 4      | int16  | Camera: X                                                                                           |
| 6      | int16  | Camera: height, **up is negative**                                                                  |
| 8      | int16  | Camera: Z                                                                                           |
| 10     | uint8  | [Position mode](#shot-mode) of the point it looks at                                                |
| 11     | uint8  | Not used                                                                                            |
| 12     | int16  | Looks at: X                                                                                         |
| 14     | int16  | Looks at: height, **up is negative**                                                                |
| 16     | int16  | Looks at: Z                                                                                         |

The number of positions in the block changes the movement:

| Positions | Movement                                  |
|-----------|-------------------------------------------|
| 1         | The camera does not move                  |
| 2         | Straight line                             |
| 3 to 32   | Curve that goes through all the positions |

![The same start and end with 2 and 3 positions, and a turn around the model with 5]({{site.baseurl}}/assets/animseq/shot_keys.jpg)

<video controls muted loop playsinline preload="none" width="900" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_shot_keys.jpg" src="{{site.baseurl}}/assets/animseq/vid_shot_keys.mp4"></video>

The point the camera looks at moves the same way.

### Position mode
{: #shot-mode .no_toc }

Says what the three numbers are relative to. The camera and the point it looks at each have their own.

For a model, the first digit is **who** and the second one **where** on it. `90` is the most used in the files of the monsters and characters:

| First digit | Who                                                            |
|-------------|----------------------------------------------------------------|
| `0` to `6`  | The entity in this slot: 0 to 2 = party, 3 and more = monsters |
| `9`         | The attacker                                                   |
| `A`         | The target                                                     |

| Second digit | Where                                                                               |
|--------------|-------------------------------------------------------------------------------------|
| `0`          | The [point that is hit](../animation-sequences/#variables), half-way along its bone |
| `1`          | The centre bone                                                                     |
| `2`, `3`     | Two other bones chosen in the skeleton                                              |
| `F`          | On the ground, under the model                                                      |

These positions turn with the model and grow with its size: the same shot frames a small monster and a big one in the same way.

The other modes:

| Mode         | Relative to                                                                            |
|--------------|----------------------------------------------------------------------------------------|
| `B0` to `EF` | The ground under the target, turned to its side of the battle. Not changed by its size |
| `F1`         | The stage. Z is reversed when a monster casts Magic or Draw                     |
| `F2`         | The ground half-way between the attacker and the target                                |
| `F3`         | Where the camera is now. The three numbers are ignored                                 |
| `F4`         | The point the camera looks at now. The three numbers are ignored                       |
| `F5`         | Half-way between the attacker (point that is hit) and the target (point that is hit)   |
| `F6`         | Half-way between the attacker (point that is hit) and the target (centre bone)         |
| `F7`         | Half-way between the attacker (centre bone) and the target (point that is hit)         |
| `F8`         | Half-way between the attacker (centre bone) and the target (centre bone)               |
| `F9`         | A place given by the code of the effect. Only for effects                              |
| `FB`         | The stage, as it is                                                                    |

The modes `F2` and `F5` to `F8` are worked out once, when the action is prepared: these places do not follow the models. `F5` to `F8` also grow with the
distance between the two, so that both stay in the picture.

![The same three numbers with nine position modes]({{site.baseurl}}/assets/animseq/shot_modes.jpg)

When a monster casts Magic or Draw, the shots of the spell are also mirrored in the other modes: their X is reversed, except in `F3`, `F4` and `FB`.

When two positions of a block have different modes, the camera glides from one to the other. With `F3` and `F4` for the first position, a block starts from
the current view: most shots join their blocks this way.

![A block that goes from the current view, F3 and F4, to a position relative to Raijin]({{site.baseurl}}/assets/animseq/shot_join.jpg)


**Example** (c0m001, shot `02`, second block): `F3` 0, 0, 0 for 15 frames, then `90` -8, 509, -874. The camera leaves from where it is and comes close to the attacker.

### Follow or not
{: #shot-follow .no_toc }

Bit 0 of the control word, for a model that moves:

- **1:** the positions are worked out once, at the start of the block. The model can leave the picture.
- **0:** they are worked out again at each frame. The camera goes with the model.

![Raijin walks: with bit 0 = 0 the camera goes with him, with 1 it stays]({{site.baseurl}}/assets/animseq/shot_follow.jpg)

<video controls muted loop playsinline preload="none" width="900" style="max-width:100%" poster="{{site.baseurl}}/assets/animseq/vid_shot_follow.jpg" src="{{site.baseurl}}/assets/animseq/vid_shot_follow.mp4"></video>

Nine blocks out of ten use 1.

### Who plays which shot
{: #who-plays-which-shot .no_toc }

Besides the scripts, the game's code plays the shots of the monster and character files:

| When                          | File                               | Shot                                                                                              |
|-------------------------------|------------------------------------|---------------------------------------------------------------------------------------------------|
| Magic, Draw and most commands | Character                          | `00` to `05`, not the same twice in a row                                                         |
| Limit break                   | Character                          | `06` or `07`                                                                                      |
| Calling a GF                  | Character                          | `10`, `11` or `12`, then the shot 3 numbers higher (`13` to `15`) when the GF leaves              |
| Victory                       | Character who made the last attack | 1 time in 4: `16` or `17`. Otherwise the shots of [`r0win.dat`](../../victory-sequence-r0windat/) |
| Magic                         | Monster                            | `00` or `01`                                                                                      |
| Attack of a monster           | Monster                            | Chosen by the [camera change](../../../main/kernel/enemy-attacks/) of the attack                  |

The conditions of each one are in [Battle Cameras](../../battle-cameras/). In the last fight, the stages of the forms of Ultimecia have no opening shot and no victory shot.

![The 16 shots of Squall]({{site.baseurl}}/assets/animseq/shot_squall.jpg)

## Function addresses

FF8_EN.exe:

| Function                          | Address   | Description                                               |
|-----------------------------------|-----------|-----------------------------------------------------------|
| `BS_UpdateCameraSequence`         | 0x509610  | Runs the script, each frame                               |
| `CameraSeq_DispatchActionOpcode`  | 0x509810  | The opcodes `00` to `BF`                                  |
| `CameraSeq_ReadSpecialVar_C3`     | 0x509640  | Reads a variable                                          |
| `CameraSeq_WriteSpecialVar_E5`    | 0x5097C0  | Writes a variable                                         |
| `CameraSeq04_ReturnViewEaseTask`  | 0x509930  | The glide of `04`                                         |
| `Battle_PlayCameraAnimation`      | 0x5099A0  | Starts the script of an effect                            |
| `BS_CameraInit`                   | 0x500F70  | Starts the script of the stage                            |
| `BS_Camera_StartShot`             | 0x503520  | Starts a shot                                             |
| `BS_Camera_PlayShotTask`          | 0x5035E0  | Moves the camera along a shot                             |
| `BS_Camera_ReadAnimation`         | 0x503C70  | Reads a block                                             |
| `BS_Camera_EaseTime`              | 0x503FE0  | Speed curve                                               |
| `BS_Camera_ResolveCoordinateMode` | 0x503AE0  | Position modes                                            |
| `BS_Camera_GetModeFrame`          | 0x50D790  | Finds what a mode is relative to                          |
| `BS_Camera_EvaluateSplinePoint`   | 0x50D1E0  | Curve through 3 positions and more                        |
| `BattleCam_PlayOpeningShot`       | 0x506190  | Chooses the shot that opens an action                     |
| `BS_R0win_PlayVictoryCamera`      | 0x5064F0  | Chooses the victory shot                                  |
| `g_BattleCam_Shots`               | 0x1D977A8 | Data: the two shots that can run at the same time         |
| `updateBattleCamera`              | 0x504060  | The battle camera, each frame: script, shots, return view |
| `BS_Camera_CaptureReturnView`     | 0x503300  | Saves the return view                                     |
| Return view                       | 0xB8B800  | Data: the saved position and target                       |
| `g_CameraSeq_Variables`           | 0x1D97728 | Data: variables 0 to 7                                    |
