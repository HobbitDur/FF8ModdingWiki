---
layout: default
title: WorldMap module runtime
parent: WorldMap
permalink: /technical-reference/worldmap/module-runtime/
---

1. TOC
{:toc}

# WorldMap module runtime

This page describes how the world map module executes at runtime: initialization, the per-frame director, and how the module hands control back to the engine (field jumps, battles, menu). Object instances, vehicles, trains and the chocobo/follower systems are detailed on the [objects and vehicles]({{ site.baseurl }}/technical-reference/worldmap/objects-vehicles/) page. For the data formats see [wmx]({{ site.baseurl }}/technical-reference/worldmap/worldmap-wmx-file-format/), [wmset]({{ site.baseurl }}/technical-reference/worldmap/worldmap-wmset-file-format/), [texl]({{ site.baseurl }}/technical-reference/worldmap/worldmap-texl-file-format/), [chara.one]({{ site.baseurl }}/technical-reference/worldmap/worldmap-character-charaone/), [encounters]({{ site.baseurl }}/technical-reference/worldmap/world-map-encounters/) and [music]({{ site.baseurl }}/technical-reference/worldmap/worldmap-music/). How the engine reaches this module is covered in [Engine startup and main loop]({{ site.baseurl }}/technical-reference/main/engine-startup-and-main-loop/).

## Module lifecycle

Like the field module, the world map is registered with three callbacks: `worldmap_init` (frame rate 30.5 fps, 320×224 viewport — 640×448 in high resolution — then `FFWorldInit`), the per-frame `FFWorldModule_worldmap_main_loop`, and `FFWorldExitSystem_worldmap_exit` (restores the viewport and frees the PSX VRAM texture pages).

The main loop is a render shell: clear/present, an optional overlay-menu sub-mode (`world_overlay_menu_state`, opened with the "info" button), and the call to `FFWorldDirector`. When the director returns 1 the loop switches back to `FFModuleHandler_main_loop`, which reads `wanted_game_mode` to decide the destination (see the mode 2 sub-state machine on the engine page).

## Initialization (FFWorldInit)

1. When entering from the field-to-world path, the world archives listed in the static table at `off_C75E80` (path + destination buffer pairs) are loaded.
2. `Wmset_ParseSections` splits the wmset file into its sections; `Wmset_SetupWorldmapVariant` applies the story-dependent map variant (savemap `WorldmapVariantFlags`).
3. Textures are uploaded to the emulated PSX VRAM (main texture list, wm39-style texture packs, drawable overlays).
4. Two rails of [rail.obj](../worldmap-rail-train-movement/) (2 KB each) are loaded: those of the ride, or of the two trains that run on the map.
5. Music starts (`PlayMusic_SdMusicPlay` when a field handed over a track, otherwise the vehicle/area default via the music changer).
6. `World_PlacePartyOnEntry` computes the spawn position (wmset section 8 entries when coming from a field, saved world coordinates when loading a save), then the camera is initialized.
7. World character models load through the world chara.one loader, and the map-segment streaming loop runs until the blocks around the player are resident (`Wmx_UpdateSegmentStreaming` — per-segment tick).
8. The player animation is selected: vehicle 49 (chocobo) uses animation 5, everything else animation 0.

## Per-frame director (FFWorldDirector)

```mermaid
flowchart TD
    A[Frame start] -->|exit pending g_World_IsLeaving| B[Fade out +16/frame<br>return 1 at 256<br>battle: immediate]
    A --> C[Input<br>locked for 24 frames on entry,<br>8 when returning from menu]
    C --> D[Movement + vehicle update,<br>camera, sky color]
    D --> E{Field entrance under player?<br>wmset FF08 warp}
    E -->|yes| F[World_RequestFieldJump<br>wanted_mode 1 + entrance id]
    D --> G{Scripted event check}
    G -->|field jump| F
    G -->|forced battle| H[wanted_mode 3 + encounter id]
    D --> I{On foot, no event?}
    I -->|random encounter roll<br>or Jumbo Cactuar| H
    D --> J{Buttons}
    J -->|menu, on foot/chocobo| K[wanted_mode 5]
    J -->|board Garden/Ragnarok| F
    J -->|info button| L[overlay menu sub-mode]
    J -->|reset combo| M[globalFieldNextModuleID = 4<br>return 1]
    D --> N[Terrain render with or without fog,<br>minimap, vehicle sounds,<br>segment streaming]
    F --> O[g_World_IsLeaving = 1]
    H --> O
    K --> O
```

Details worth knowing:

* **Exit transition** — `g_World_IsLeaving` is set when the party leaves the map, whatever the destination. While set, the screen fades (`world_exit_fade_counter` += 16 per frame, done at 256) and the director then returns 1; a battle exit skips the fade.
* **Order** — field entrances, scripted events and random encounters come first, the buttons after them, all in the same frame. On PlayStation the frame stops as soon as a battle or a field is chosen. On PC it goes on: pressing Menu on the exact frame a battle is chosen opens the menu and the battle is lost (see [Bugs of the original game]({{ site.baseurl }}/technical-reference/list/game-bugs/#menu-battle)).
* **Input** — pad state is double-buffered in `world_input_states[2]` with `world_input_frame_parity` selecting the current frame; "pressed this frame" is computed by XOR with the previous frame. Menu = bit 0x20, info menu = bit 0x800, board vehicle uses the same edge detection.
* **Field entrances** — walking onto an entrance region runs the wmset scripts' `FF08` warp (sections 7 and 36); the returned index is the entry in `wm2field.tbl` that the module handler uses to place the party in the destination field. Boarding the mobile Balamb Garden (vehicle 48) or the Ragnarok (vehicle 50) jumps to fixed entrances 65 and 44 (their interior fields); entrances 17/44/65 also update savemap `WorldmapVariantFlags` bit 0x20 depending on whether the vehicle can stay parked at the current position (`World_FindDismountPosition` probes).
* **Encounters** — random encounters only roll while on foot with no active event: a scripted-event check first (the [world-map script VM]({{ site.baseurl }}/technical-reference/worldmap/script-vm/) evaluating wmset section 36), then the standard roll (`World_RollEncounter`) and the Jumbo Cactuar special encounter. The chosen encounter ID goes to `wanted_game_mode` exactly like a field-triggered battle.
* **Menu** — only available on foot or on a chocobo (`world_currentVehicle` < 10 or 128); vehicles keep the button inactive. When the menu closes, the pad is locked for 8 frames during the fade in.
* **Minimap** — `world_minimapMode`: 1 = corner planet minimap, 2 = corner zoomed map, 3 = fullscreen map.
* **Streaming** — map segments stream in continuously around the player; the loader state pauses when a music change is in flight (`World_MusicChanger`).
* **Fog toggle** — the registry flag `WORLDMAP_WITHOUT_FOG` (GraphicsGF bit) selects between the fogged and fogless terrain renderers each frame.
* **State of the map** — `g_World` is a small struct: +0 is what the map is doing (see the [list of states]({{ site.baseurl }}/technical-reference/worldmap/worldmap-wmsetxx-file-format/#world-map-states)), +2/+3 the two rails of `rail.obj` in use (0xFF = none), +4 the pending field entrance. `World_UpdateTrains` moves the trains along their rails each frame and says which ones have arrived.
* **Speed** — the map runs at 30 frames per second. On PlayStation it runs at 20 while the Ragnarok flies; on PC it stays at 30 with the same distance per frame, so the ship is 1.5 times faster, and so are the trains and animated textures during the flight (see [Bugs of the original game]({{ site.baseurl }}/technical-reference/list/game-bugs/#ragnarok)).

## Vehicle IDs observed in the director

| `world_currentVehicle` | Meaning |
|------------------------|---------|
| 0–9 | On foot (party leader model) |
| 16–22 | Riding trains |
| 32–40, 132 | Cars (consume Fuel item 0xA2 every 0x20000 distance units) |
| 48 | Balamb Garden — mobile (clearance radius 700) |
| 49 | Chocobo (boarding music 2, animation 5, runs away when the party gets off) |
| 50 | Ragnarok (clearance 528, boarding music 5 "Ride On", map-screen fly-to) |
| 64–66 | Boats (incl. White SeeD ship) |
| 128 | On-foot variant (grouped with 0–9 everywhere) |

The mapping was verified via `World_GetVehicleClearanceRadius` (Garden 700 / Ragnarok 528 / cars 256) and `World_GetBoardingMusicTrack` (49 → chocobo theme, 50 → Ragnarok theme).

## Function addresses

| Function | Address | Description |
|---|---|---|
| `worldmap_init` | 0x53EFC0 | Module init (viewport + FFWorldInit) |
| `FFWorldInit` | 0x53F310 | Archive loading, wmset parsing, spawn, streaming warm-up |
| `FFWorldModule_worldmap_main_loop` | 0x53F0F0 | Module main loop (render shell) |
| `FFWorldExitSystem_worldmap_exit` | 0x53F070 | Module exit (viewport restore, VRAM free) |
| `FFWorldDirector` | 0x53FAC0 | Per-frame world logic (diagram above) |
| `World_HandleInputs` | 0x5573C0 | Pad/keyboard → movement intents |
| `World_CameraControl` | 0x552AD0 | Camera update |
| `World_GetTrainStationExitEntrance` | 0x54CD40 | `wm2field.tbl` entrance (52, 53, 55) for leaving a train at a station |
| `World_RequestFieldJump` | 0x544630 | Sets wanted_game_mode = 1 + entrance id, starts exit |
| `World_RollEncounter` | 0x541C80 | Random encounter roll |
| `World_JumboCactuarEncounter` | 0x54E730 | Jumbo Cactuar special encounter |
| `World_MusicChanger` | 0x543340 | Area/vehicle music transitions |
| `Wmx_UpdateSegmentStreaming` | 0x5531F0 | Streaming: remaining segments around player |
| `Wmset_ParseSections` | 0x542DA0 | wmset section table parsing |
| `World_UpdateTrains` | 0x545480 | Moves the trains along their rails |
| `World_GetVehicleClearanceRadius` | 0x54D9C0 | Vehicle clearance radius (Garden/Ragnarok/cars) |
| `World_GetBoardingMusicTrack` | 0x5447A0 | Boarding music track per vehicle |
| `g_World` | 0x2036B70 | State of the map, rails in use, pending entrance (global) |
| `World_PlacePartyOnEntry` | 0x548080 | Places the party from wmset section 8 or the save |
| `jumpFromFieldToWorldmap` | 0x522200 | Field-side hand-over before entering the module |
| `g_World_IsLeaving` | 0x203ED2C | Exit-transition flag (all destinations) |
| `world_exit_fade_counter` | 0x2040078 | Exit fade progress (0→256) |
| `world_module_first_frame` | 0x203FD50 | First-frame flag |
| `world_input_lock_frames` | 0x203FD54 | Input lock countdown after entry |
| `world_input_states` | 0x203FDE8 | Double-buffered pad state (2 dwords) |
| `world_input_frame_parity` | 0x20409BC | Which input buffer is current |
| `world_overlay_menu_state` | 0x2036AE0 | Info-menu overlay sub-mode |
| `world_currentVehicle` | 0x20409E0 | Current vehicle ID (table above) |
| `world_minimapMode` | 0xC75CF8 | Minimap display mode (1–3) |
| `WORLD_MAP_COORD_X/Y/Z` | 0x203EE80/84/88 | Player world position |
| `wanted_game_mode` | 0x2036B4C | Destination handed to the module handler |

Addresses are for FF8_EN.exe (2000 PC release) as mapped in IDA (image base 0x400000).
