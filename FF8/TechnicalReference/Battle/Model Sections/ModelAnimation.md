---
title: Model animation
layout: default
parent: Model file sections
permalink: /technical-reference/battle/model-sections/model-animation/
nav_order: 3
author: HobbitDur
---

1. TOC
{:toc}

## Model animation

The movements of the model: for each frame, how much each bone turns. The [animation sequences](../animation-sequences/) choose which animation is played, by its number.

![Two animations: a jump of Raijin, and Blobra whose arm is stretched by the scale of its bones]({{site.baseurl}}/assets/monster/animation_frames.jpg)

### Header (data sub table)

| Offset | Length                  | Description                                          |
|--------|-------------------------|------------------------------------------------------|
| 0      | 4 bytes                 | Number of animations (1 to 50 in vanilla)            |
| 4      | nbAnimations \* 4 bytes | Animation positions, from the start of the section   |
| Varies | Varies                  | [Animations](#animation)                             |

### Animation

| Offset | Length | Description      |
|--------|--------|-------------------|
| 0      | 1 byte | Number of frames (1 to 140 in vanilla) |
| 1      | Varies | Animation frame  |

### Animation frame

Each frame is one vector location and BonesCount*RotationVectorData. Vector location moves the model, and the other values turn its bones.
When an animation starts, the position and all the rotations are 0. Frame 0 is then read like the others, so it holds the whole starting pose.

The frames work accumulatively, so in order to get the final rotation at in example frame 5, you have to add all rotations from frames 0,1,2,3 and 4.
(The location vector deltas accumulate the same way, into the root-translation fields of the [skeleton](../skeleton/) header. Per-bone **scale** values, on the other hand, are absolute — see below.)

| Offset | Length                          | Description                                                                                   |
|--------|---------------------------------|-----------------------------------------------------------------------------------------------|
| 0      | LocationVectorData              | LocationVectorData                                                                            |
| Varies | 1 BIT                           | Mode bit: 1 = every RotationVectorData of this frame carries the per-bone scale channels      |
| Varies | RotationVectorData * bonesCount | Rotation Vector data per bone                                                                 |

The **mode bit** is stored into the skeleton's per-bone-scale flag each frame (the byte at offset 1 of the [skeleton](../skeleton/) header). It selects, for that frame only, which of the two bone-transform paths the engine uses: rotation-only, or rotation + per-bone scale.

### Location vector data

| Offset | Length       | Description |
|--------|--------------|-------------|
| 0      | PositionType | Location X  |
| Varies | PositionType | Location Y  |
| Varies | PositionType | Location Z  |

### Rotation vector data

| Offset | Length                        | Description                                    |
|--------|-------------------------------|------------------------------------------------|
| 0      | RotationType                  | Rotation X                                     |
| Varies | RotationType                  | Rotation Y                                     |
| Varies | RotationType                  | Rotation Z                                     |
| Varies | ScaleChannel (see below)      | Bone scale X — only present when the frame's mode bit is 1 |
| Varies | ScaleChannel                  | Bone scale Y — idem                            |
| Varies | ScaleChannel                  | Bone scale Z — idem                            |

### Scale channel

The three optional 16-bit payloads are **per-bone scale factors** — FF8's squash-and-stretch animation system. Each channel is:

| Offset | Length                        | Description                                    |
|--------|-------------------------------|------------------------------------------------|
| 0      | 1 BIT                         | Payload present                                |
| Varies | 0 if not present, else 16 BITs| Scale value − 1024                             |

How they work:

- The final scale is `payload + 1024` when the payload bit is set, and exactly **1024 when it is not** — and 1024 means **1.0 (neutral)**. So an absent payload is not "no data", it is "reset this bone's scale to normal".
- Unlike rotations, scale values are **absolute per frame**, not accumulated.
- Scale is **hierarchical**: at transform time a child bone's effective scale is `parent_scale × value / 1024`, so scaling a parent squashes its whole subtree.
- The values land in the bone's `scaleX/scaleY/scaleZ` fields (offsets 10/12/14 of the [skeleton](../skeleton/) bone struct); when the frame's mode bit is 0 the engine takes the rotation-only path and those fields are ignored.

In vanilla, 22 monsters use the scale channels, in 259 of the 3103 animations, with values from 0.7 to 1.2 most of the time: soft monsters (Blobra, Gerogero, Abyss Worm, Funguar, Tonberry King, Creeps, Forbidden, Imp, Torama, Gargantua, Abadon, Elvoret, Elnoyle), machines with sliding parts (X-ATM092, both BGH251F2, Mobile Type 8, Droma), Odin and Fujin.
A viewer that ignores them shows these monsters wrong. The others look right without them.

### Position type

Position is BIT length. First we read the count of bits to read by reading first 2 bits.

| Offset | Length           | Description      |
|--------|------------------|-------------------|
| 0      | 2 BITs           | PositionTypeBits |
| 0+0b11 | PositionTypeBits | Vector axis      |

#### PositionTypeBits

| PositionTypeBits value | Bits to read for one vector axis |
|-------------------------|-----------------------------------|
| 0b00                   | 3                                 |
| 0b01                   | 6                                 |
| 0b10                   | 9                                 |
| 0b11                   | 16                                |

### Rotation type

Rotation is also BIT length. First read first bit to see, if there's rotation data. If no, continue. If yes, then read the rotation data similar to Position
Type

| Offset  | Length           | Description                           |
|---------|-------------------|-----------------------------------------|
| 0       | 1 BIT            | IsRotationTypeAvailable               |
| 0+0b1   | 2 BIT            | RotationTypeBits                      |
| 0+0b100 | RotationTypeBits | Rotation vector axis (pitch/yaw/roll) |

#### RotationTypeBits

| RotationTypeBits value | Bits to read for one vector axis |
|------------------------|----------------------------------|
| 0b00                   | 3                                |
| 0b01                   | 6                                |
| 0b10                   | 8                                |
| 0b11                   | 12                               |

### Bitstream details

- Bits are read **LSB-first** within each byte.
- Multi-bit values (position, rotation, scale payloads) are **sign-extended** from their bit width.
- The stream is continuous across frames — frames are **not** byte-aligned; the engine saves its byte+bit position between rendered frames and resumes there.

### Speed: Haste and Slow

One frame is read per battle tick (15 per second). Haste and Slow only change the idle animation, when it starts again: the attacks and the other actions keep their speed.

![The frames of an animation of 8 frames, at each battle tick, with Haste, normal and with Slow]({{site.baseurl}}/assets/monster/animation_speed.png)

- **Haste:** two frames are read per tick.
- **Slow:** each frame is read twice, and half of its values is added each time. Only frame 0 is applied at once. An animation of N frames lasts 2 x N - 1 ticks.

See [Battle model animation timing](../../battle-model-animation-timing/) for the details.

### Reference (names & addresses)

FF8_EN.exe:

| Name                                | Address    | Role                                                                    |
|-------------------------------------|------------|-------------------------------------------------------------------------|
| `Battle_ReadAnimation`              | `0x508F90` | Per-frame decoder: location vector, mode bit, per-bone rotations/scales  |
| `BattleAnim_ReadSignedBits`                         | `0x5092A0` | Reads n bits LSB-first, sign-extends                                     |
| `Battle__ReadPositionType`          | `0x509320` | 2-bit type + {3,6,9,16}-bit signed value                                 |
| `Battle__ReadRotationType`          | `0x509370` | 1 presence bit, then 2-bit type + {3,6,8,12}-bit signed value            |
| `Battle__ReadBoneScale`             | `0x5093F0` | 1 presence bit; absent → 1024 (neutral), present → 16-bit payload + 1024 |
| `BattleModel_BuildBoneMatricesFromPose` | `0x508C90` | Builds the bone matrices, with or without the scales |
| `Battle_StartAnimation` | `0x509440` | Puts the pose back to 0, applies Slow to the length, reads frame 0 |
| `Battle_QueueAnimation` | `0x509520` | Chooses Haste or Slow for the next animation |
| `g_BattleAnim_PosDeltaWidths`                | `0xB8B9F0` | {3, 6, 9, 16} bit-count table                                            |
| `g_BattleAnim_RotDeltaWidths`                | `0xB8B9F4` | {3, 6, 8, 12} bit-count table                                            |
