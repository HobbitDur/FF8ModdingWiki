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

## Camera sequence

A camera sequence is the small script that chooses **which camera shots** a battle shows, and when. It uses the same byte-code as the
[animation sequences](../animation-sequences/): same [calculations and jumps](../animation-sequences/#calculations), with its own opcodes and
variables.

The shots themselves (where the camera is, what it looks at, for how long) are not in the script: they are key-framed movements stored next to it,
in the [camera animation collection](../../battle-stage-x/#camera-animations-collection).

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

### Which files have one

| Where                                                             | Script | Shots | Started by                                |
|-------------------------------------------------------------------|--------|-------|-------------------------------------------|
| [Battle stages](../../battle-stage-x/#camera-data) (`a0stgXXX.x`) | Yes    | Yes   | The start of the battle (`BS_CameraInit`) |
| Attack effects: 221 in `FF8_EN.exe`, others in their own files    | Yes    | Yes   | The effect, when it begins                |
| [`r0win.dat`](../../victory-sequence-r0windat/) section 2         | Yes    | Yes   | The victory                               |
| Monsters, section 6                                               | **No** | Yes   | The game itself, see below                |
| Characters (`dXcXXX.dat`), section 5                              | **No** | Yes   | The game itself, see below                |

Monster and character files only hold **shots**: the section starts directly with the number of sets (1 for most monsters, 2 for characters), with no
header and no script. The game's code chooses the shot that opens their action, see [Battle Cameras](../../battle-cameras/). Among the monsters, 133
files have shots and 66 have none.

When there is a script, the data starts with this header:

| Offset | Length | Description                                          |
|--------|--------|------------------------------------------------------|
| 0      | uint16 | Number of pointers, always 2. Not read               |
| 2      | uint16 | Position of the script, from the start of the header |
| 4      | uint16 | Position of the shots, from the start of the header  |
| 6      | uint16 | Size of the whole. Not read                          |

## Shot numbers

Shots are stored in sets of 8. In a shot number, the first hexadecimal digit is the **set** and the second one the **shot** in this set (0 to 7):
`00 13` plays shot 3 of set 1. If the set does not exist, or if the shot is empty, nothing plays.

![Three shots of set 0 on the same stage: start, after 2 seconds, end]({{site.baseurl}}/assets/animseq/cam_shots.jpg)

## How a script runs

- The script runs until `01` (goes on at the next frame) or `02` (ends for good).
- `00` and `05` **start** a shot and go on at once. To wait for its end, test [variable 0x10](#variables).
- When a shot is over, the camera stays where it is, until another shot or a return to the battle's view.
- The **return view** is the one the battle rests on between the actions. `03` saves it, `04` and `08` go back to it. A shot can also save it by itself:
  when bits 1 to 5 of its control word are 0x1E.
- While the player is choosing a target on the models, the battle goes back to the return view, unless [flag 0x8000](#opcodes) is set.

## Opcodes

| Opcode       | Description                                                                                                                                              | Used by             |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| `00 XX`      | Play shot XX                                                                                                                                             | 69 effects          |
| `01`         | Wait for the next frame                                                                                                                                  | Stages, 2 effects   |
| `02`         | End of the script. The shot goes on                                                                                                                      | All                 |
| `03`         | Save the current view as the return view, and clear flag 0x8000                                                                                          | Stages, 2 effects   |
| `04 XX`      | Glide back to the return view in XX frames, fast at first and slower at the end                                                                          | *never used*        |
| `05 XX`      | Play the shot whose number is in [variable](#variables) XX                                                                                               | Stages, 152 effects |
| `06`         | Set flag 0x8000: the camera goes back to the return view when the effect ends. `00` and `05` also set it, unless the attacker's opening shot was allowed | 3 effects           |
| `07`         | Clear flag 0x8000                                                                                                                                        | *never used*        |
| `08`         | Back to the return view at once                                                                                                                          | 62 effects          |
| `09 XX`      | Nothing. XX is skipped                                                                                                                                   | *never used*        |
| `0A` to `BF` | Like `08` then `02`                                                                                                                                      | *never used*        |
| `C0` to `F3` | [Calculations and jumps](../animation-sequences/#calculations), as in the animation sequences. `E4` hangs the game                                       | All                 |

![Back to the return view: at once with 08, in 10 or 30 frames with 04, and 04 during a shot]({{site.baseurl}}/assets/animseq/cam_return.jpg)

**Wait for the end of the shot before `04`.** If the shot is still running, the camera glides to the return view, then jumps back to the shot (last row).
`08` stops the shot, so it works at any time.

## Variables

`C3 XX` reads a variable, `E5 XX` writes it. A dash means that writing does nothing.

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

### Variable 0

| Script        | Value at the start                                                                                                            |
|---------------|-------------------------------------------------------------------------------------------------------------------------------|
| Battle stage  | The opening shot of the encounter: one of [the two in scene.out](../../battle-structure-sceneout/#camera-data), at random     |
| Attack effect | The shot of the attacker that has just played: 0 to 5 for a character, 8 for the magic of a monster, **-1 if there was none** |

Most effects start by testing it: with -1, they end at once and the camera does not move. This is why the camera of the same spell does not play every
time.

### Size of the target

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

## Example: the script of most spells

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

## Function addresses

FF8_EN.exe:

| Function                         | Address   | Description                                               |
|----------------------------------|-----------|-----------------------------------------------------------|
| `BS_UpdateCameraSequence`        | 0x509610  | Runs the script, each frame                               |
| `CameraSeq_DispatchActionOpcode` | 0x509810  | The opcodes `00` to `BF`                                  |
| `CameraSeq_ReadSpecialVar_C3`    | 0x509640  | Reads a variable (older name: `a3ParamAnimSeqForCamera`)  |
| `CameraSeq_WriteSpecialVar_E5`   | 0x5097C0  | Writes a variable                                         |
| `CameraSeq04_ReturnViewEaseTask` | 0x509930  | The glide of `04`                                         |
| `Battle_PlayCameraAnimation`     | 0x5099A0  | Starts the script of an effect                            |
| `BS_CameraInit`                  | 0x500F70  | Starts the script of the stage                            |
| `BS_GetCameraAnimationPointer`   | 0x503520  | Starts a shot                                             |
| `ProcessCameraAnimation`         | 0x5035E0  | Moves the camera along a shot                             |
| `updateBattleCamera`             | 0x504060  | The battle camera, each frame: script, shots, return view |
| `BS_Camera_CaptureReturnView`    | 0x503300  | Saves the return view (older name: `sub_503300`)          |
| Return view                      | 0xB8B800  | Data: the saved position and target                       |
| `CURRENT_CAMERA_ANIMATION`       | 0x1D97728 | Data: variables 0 to 7                                    |
