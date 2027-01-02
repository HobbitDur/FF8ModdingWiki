---
layout: default
title: WorldMap objects and vehicles
parent: WorldMap
permalink: /technical-reference/worldmap/objects-vehicles/
---

1. TOC
{:toc}

# WorldMap objects and vehicles

Runtime companion to the [module runtime]({{ site.baseurl }}/technical-reference/worldmap/module-runtime/) and [script VM]({{ site.baseurl }}/technical-reference/worldmap/script-vm/) pages: how the world map manages its object instances (vehicles, trains, the player, special models) each frame. Addresses for FF8_EN.exe, image base 0x400000.

## Object instance table

Every visible world object is an entry in `world_object_instances` (up to 64 entries of 40 bytes, count in `world_object_count`). The table is rebuilt on world load by `World_BuildObjectInstanceList` from the wmset spawn script (opcodes FF13/FF14) plus savemap state.

| Offset | Type | Meaning |
|--------|------|---------|
| 0x00 | s32 | world X |
| 0x04 | s32 | altitude |
| 0x08 | s32 | **negated** world Y (engine convention) |
| 0x0C | s32 | spawn info (low word = initial yaw source) |
| 0x10 | u8 | model id (wmset object model) |
| 0x11 | u8 | anim mode 0–4 (1 = spin Z, 2 = set Y, 3 = spin Y, 4 = fixed pitch + spin Z — propellers, windmills) |
| 0x12 | s8 | model slot for animated models (< 64); −1 = static wmset model (id ≥ 64) |
| 0x13 | s8 | in-range flag (on loaded map area; required for touch/board and script FF17) |
| 0x14 | s16×3 | rotation pitch / yaw / roll |
| 0x1C | s16×3 | camera-relative render position |
| 0x24 | u8 | visible (on-screen this frame; tested by script FF17) |

A secondary 4-entry table (`world_extra_object_instances`) uses the same layout. Reserved slot indexes (0xC76640–0xC7665C) track the player, the chocobo, the chicobo, the Ragnarok, the car, both Balamb Garden instances, and a **Jumbo Cactuar object that only spawns while GF Cactuar is not owned**.

Per frame, `World_UpdateAndPlaceEntityModels` recomputes in-range flags and relative positions (with map wrap-around), applies anim-mode rotations, projects objects on the walkmesh, and draws (`World_DrawObjectShadow` adds the 2-quad projected shadow). `World_FindTouchedObject` scans for collision and facing (`world_touched_object_idx` / `world_facing_object_idx` — consumed by script conditions FF1A–FF1D).

## Vehicles

Verified vehicle id mapping (see the module-runtime page table): 0–9/128 on foot, 16–22 trains, 32–40/132 cars, 48 Balamb Garden, 49 chocobo, 50 Ragnarok, 64–66 boats. `Wm_ModelIdToVehicleCode`/`Wm_VehicleCodeToModelId` convert between wmset model ids and vehicle codes (Ragnarok = model 1, chocobo = 2, chicobo = 3, Balamb Garden = 64/65, train = 70, cars = 73–75/81–87, ships = 77/78).

* **Boarding** — `World_HandleVehicleBoardingInput`: Cross-button board/disembark with proximity checks, camera-mode toggle, starts the docking state machine (`World_UpdateDockingTransitions`: see the [list of states]({{ site.baseurl }}/technical-reference/worldmap/worldmap-wmsetxx-file-format/#world-map-states)) and boarding music (`World_GetBoardingMusicTrack`).
* **Dismount** — `World_FindDismountPosition` probes 8 directions around the vehicle for a walkable spot (walkability bits, height difference < 200, no blocking entity); failure sets the savemap "vehicle cannot park" flag used by `World_RequestFieldJump`.
* **Steering** — `World_UpdateVehicleSteeringAndCamera` integrates heading/velocity per vehicle class each frame (Ragnarok gets bank + pitch), with chase-camera yaw follow and coordinate wrap-around.
* **Altitude** — `World_ComputeVehicleAltitude`: ground for foot/cars, hover for Garden (ground −128..−256), free flight for Ragnarok (max height 3584, approach ground −200 on landing).
* **Fuel** — vehicles 32 and 34 to 40 use Fuel (item 162), the yellow car (33) does not. The distance driven is added up in the save and one Fuel is used every 131,072 units, half the width of the map. A road counts for half, a railway or the desert for double. A message then says how many are left. **Without Fuel** nothing is counted and the car runs at a quarter of its top speed; the party does not have to get off.
* **Trains** — two line structs built by `World_InitTrainLines` from 2048-byte track blocks (16-byte polyline nodes); 3–5 cars of 52 bytes each move along the track (`World_MoveTrainCarAlongTrack`, 30-frame station stops), coupled by cumulative car-length offsets, and are projected/oriented on the walkmesh. Station boarding (`World_UpdateTrainStationBoarding`) costs 3000 gil and runs through the station scripts of wmset section 11. A train that runs backward does not brake before the end of its line (see [Bugs of the original game]({{ site.baseurl }}/technical-reference/list/game-bugs/#train)).
* **Chocobo auto-run** — on dismount, a small path VM (`World_ChocoboPathfindStateMachine`) incrementally searches walkable triangles with backtracking, keeps the best path, then replays it to run the chocobo away. The chicobo follower instead replays the player's 16-entry position-history ring with a delay (`World_UpdateFollowerTrail`). When the chocobo runs toward the west or the south, it skips points of its path and disappears after about 3 seconds, in plain view (see [Bugs of the original game]({{ site.baseurl }}/technical-reference/list/game-bugs/#chocobo)).

### Speeds

In units per frame, for a map 262,144 units wide and 30 frames per second.

|                        | On foot                        | Chocobo | Cars                  | Balamb Garden | Ragnarok                                    |
|------------------------|--------------------------------|---------|-----------------------|---------------|---------------------------------------------|
| Top speed              | 31                             | 63      | 64, or 16 without Fuel | 64            | 200                                         |
| Gains / loses          | at once                        | at once | 2 / 4                 | 7 / 16        | 15 / 16                                     |
| Turns (4096 = a turn)  | at once up to 22.5°, else 512  | same    | 32                    | 16            | 32, leaning up to 22.5°                     |
| Height                 | ground                         | ground  | ground                | just above the ground | 59 per frame, up to 3584             |

Going backward is as fast as going forward. In the default view, a vehicle turned more than 45° away from the camera turns half as fast.

The automatic flight of the Ragnarok slows down under 4096 units and stops within 3072 × 2048 units of the place, or when Triangle is pressed.

## Rendering scaffolding

`FFWorldInit` sets up double-buffered PSX-style draw/display environments and ordering tables (`World_InitRenderBuffers`), pre-built primitive pools for terrain polys, the polygons of the planet minimap (64 quads and 64 triangles), ground decals and the sky (two gradients, clouds and, at night, stars). Per frame: `World_SelectSkyFogParams` (Ragnarok-airborne preset vs default), `World_DrawSkyAndHorizon` (camera-yaw-scrolled sky quads), `World_SpawnVehicleTerrainEffects` (dust/spray/wake/splash per ground type), `World_UpdateAndRenderGroundDecals` (48-byte trail entries projected on the walkmesh).

## Function addresses

| Function | Address | Description |
|---|---|---|
| `World_BuildObjectInstanceList` | 0x544860 | Rebuilds the object instance table on world load |
| `World_SpawnObjectInstance` | 0x545280 | Adds one entry to the object instance table |
| `World_UpdateAndPlaceEntityModels` | 0x5472C0 | Per-frame in-range/position/anim update and draw |
| `World_FindTouchedObject` | 0x548CD0 | Collision/facing scan for touch and script conditions |
| `World_DrawObjectShadow` | 0x54C6C0 | Draws the 2-quad projected object shadow |
| `Wm_ModelIdToVehicleCode` | 0x546F90 | wmset model id to vehicle code |
| `Wm_VehicleCodeToModelId` | 0x546E10 | Vehicle code to wmset model id |
| `World_ApplyVehiclePlacementRequests` | 0x54D6A0 | Moves a vehicle a story event asked to move (wmset section 35) |
| `World_SaveWorldStateToSavemap` | 0x549E80 | Saves world object/vehicle state to the savemap |
| `World_GetOffTrainAtStation` | 0x548AF0 | Puts the party off a train, at the place given by wmset section 12 |
| `World_GetVehicleClearanceRadius` | 0x54D9C0 | Vehicle clearance radius (Garden/Ragnarok/cars) |
| `World_GetBoardingMusicTrack` | 0x5447A0 | Boarding music track per vehicle |
| `Wm_MsgWindow_Show/ShowAsk/Close` | 0x543790/0x5438D0/0x543A40 | World message-window open/ask/close |
| `world_object_instances` | 0x20426C0 | Object instance table (global) |
| `World_UpdateVehicleSteeringAndCamera` | 0x557A90 | Per-frame heading/velocity/chase-camera update |
| `World_ComputeVehicleAltitude` | 0x53ECE0 | Ground/hover/flight altitude per vehicle class |
| `World_HandleVehicleBoardingInput` | 0x54A7F0 | Board/disembark input handling |
| `World_UpdateDockingTransitions` | 0x54B460 | Docking state machine |
| `World_FindDismountPosition` | 0x53E7A0 | Probes for a walkable dismount spot |
| `World_UpdateCarFuelConsumption` | 0x54FDA0 | Car fuel decrement and display |
| `World_InitTrainLines` | 0x545330 | Builds train line structs from track blocks |
| `World_MoveTrainCarAlongTrack` | 0x545B20 | Moves a train car along its track |
| `World_UpdateTrainStationBoarding` | 0x5484B0 | Train station boarding sequence |
| `World_ChocoboPathfindStateMachine` | 0x54DCF0 | Chocobo auto-run pathfinding |
| `World_UpdateFollowerTrail` | 0x54DAD0 | Chicobo follower trail replay |
| `World_SpawnVehicleTerrainEffects` | 0x550070 | Dust/spray/wake/splash per ground type |
| `World_UpdateFullMapScreen` | 0x543CB0 | Fullscreen map rendering |
| `world_extra_object_instances` | 0xC76588 | Secondary 4-entry object table (global) |
| `world_msg_windows[13]` | 0xC761A0 | World message-window slot array (global) |
