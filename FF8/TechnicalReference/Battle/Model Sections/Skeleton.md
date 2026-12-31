---
title: Skeleton
layout: default
parent: Model file sections
permalink: /technical-reference/battle/model-sections/skeleton/
nav_order: 1
author: HobbitDur
---

1. TOC
{:toc}

## Skeleton

The bones of the model: how they are attached, how long they are, and how big the whole model is. The pose itself is not here, it comes from the [model animation](../model-animation/).

![Raijin: his bones with their numbers, and his four anchor bones]({{site.baseurl}}/assets/monster/skeleton.jpg)

### Header

| Offset | Length                      | Description                                                           |
|--------|-----------------------------|-----------------------------------------------------------------------|
| 0      | 1 byte                      | Number of bones (71 at most in vanilla)                               |
| 1      | 1 byte                      | [Per-bone-scale flag](#per-bone-scale-flag), 0 in the files           |
| 2      | s16                         | [Model scale](#model-scale)                                           |
| 4      | 1 byte                      | [Anchor bone](#anchor-bones) `F0`                                     |
| 5      | 1 byte                      | [Anchor bone](#anchor-bones) `F1`: the centre of the model            |
| 6      | 1 byte                      | [Anchor bone](#anchor-bones) `F2`                                     |
| 7      | 1 byte                      | [Anchor bone](#anchor-bones) `F3`                                     |
| 8      | 3 * s16                     | [Root position](#values-of-the-current-pose) X, Y, Z. Not used in the file |
| 14     | 2 bytes                     | Always 0, never read                                                  |
| 16     | Number of bones \* 48 bytes | [Bones](#bone)                                                        |

### Bone

| Offset | Length  | Description                                                                                     |
|--------|---------|-------------------------------------------------------------------------------------------------|
| 0      | s16     | Parent bone, -1 for the root. A parent always comes before its children                         |
| 2      | s16     | Bone size: how far its children are, along its Z axis. Negative in every file, 0 for the root   |
| 4      | 3 * s16 | [Rotation](#values-of-the-current-pose) X, Y, Z (4096 = 360°). Not used in the file             |
| 10     | 3 * s16 | [Scale](#values-of-the-current-pose) X, Y, Z (1024 = 1.0). Not used in the file                 |
| 16     | 20 bytes | Workspace of the game: the rotation matrix of the bone, 3x3 s16 and 2 bytes of padding          |
| 36     | 3 * s32 | Workspace of the game: the position of the bone                                                 |

A bone starts where its parent ends: at the position of the parent, plus the size of the parent along the Z axis of the parent. The three rotations are applied in the order Z, Y, X.

### Values of the current pose

The root position, the rotations and the scales are where the game keeps the pose while it plays an animation. Each time an animation starts, the root position and the rotations of all the bones go back to 0, then
[each frame adds its own](../model-animation/#animation-frame). So what the file has there is never used, and changing it does nothing. The last 32 bytes of each bone are a workspace too.

As each monster needs its own pose, two monsters of the same kind share all the sections of the file except this one: the skeleton is copied for each of them.

### Per-bone-scale flag

When it is 1, the scale of each bone is applied. The game sets it at each frame, from the [mode bit](../model-animation/#animation-frame) of the animation.

### Model scale

The size of the whole model, 4096 = 1.0 for the bone sizes and the vertices. The root position is multiplied by 16 times more.

| Model                             | Model scale |
|-----------------------------------|-------------|
| Fastitocalon-F (the smallest)     | 73          |
| Most human-sized monsters         | 120 to 210  |
| Ultimecia, last form (the biggest)| 8754        |

At the start of the battle, the game also keeps this value multiplied by 4 on the entity. The [animation sequences](../animation-sequences/) use it in their distances and speeds (`C3 10` and `C3 11`): a big monster is approached from farther away.

### Anchor bones

Four bones that the rest of the game can ask for without knowing the skeleton: an effect, a camera shot or an [animation sequence](../animation-sequences/) uses the bone number `F0` to `F3`, and gets the bone written here.

- The low 7 bits are the number of the bone.
- The bit `0x80` means the end of this bone, instead of the point asked. No vanilla monster uses it.
- `F1` is the centre of the model: [Scan]({{site.baseurl}}/technical-reference/exedata/scan/) aims its camera at it.

### Reference (names & addresses)

FF8_EN.exe:

| Name                                    | Address    | Role                                                        |
|-----------------------------------------|------------|-------------------------------------------------------------|
| `Battle_StartAnimation`                 | `0x509440` | Puts the pose back to 0 and reads the first frame           |
| `BattleModel_BuildBoneMatricesFromPose` | `0x508C90` | Computes the matrix and the position of each bone           |
| `GetEffectSpawnPosition`                | `0x502170` | Position of a bone, or of an anchor bone (`F0` to `F3`)     |
| `BattleModelCache_CloneSkeleton`        | `0x507740` | Copies the skeleton for a second monster of the same kind   |
