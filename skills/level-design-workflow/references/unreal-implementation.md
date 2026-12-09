# Unreal Implementation Guide for Level Design

Engine features and names change between 5.x versions. Check the version and available plugins through MCP before relying on any item here.

## 1. Whitebox tooling

- **Modeling Mode** (preferred) or simple static meshes (cubes, ramps, stairs) for blockout. BSP/Brushes are legacy; use them only for very quick tests.
- **Grid snapping:** choose a grid (for example 50 or 100 cm for rooms; smaller for details) and rotate/scale snap; keep everything grid-aligned.
- **Blockout material:** one neutral material with a grid/checker texture; use colour-coded instances (path, danger, interact, cover) so the whitebox reads.
- **Whitebox kit:** build prefabs (Level Instances / Packed Level Actors) for walls, doors, stairs, cover, platforms at metrics-correct sizes.
- **Metrics room:** a small test map with the mannequin, jump gaps, step heights, doorways, cover heights and ranges. Walk it in PIE to verify the sheet.
- **Scale reference:** keep a mannequin or marker next to new geometry while building.

## 2. Level organization

- **Persistent Level** holds the framework (lighting setup, post process, game logic anchors); area content lives in sublevels or in World Partition.
- **World Partition** for large or collaborative maps (streaming by cells, One File Per Actor). Choose cell size and loading ranges for the world and target hardware; validate with streaming tests.
- **Data Layers** per discipline or state (Layout, Gameplay, Art, Lighting, Audio, Variants such as "Day"/"Night", "Pre/Post event"). Editor layers for authoring, runtime layers for gameplay changes.
- **Level Instances / Packed Level Actors** for reusable rooms and kitbash pieces.
- **Outliner folders** by area and function (`/Gameplay/Encounters`, `/Gameplay/Checkpoints`, `/Art/Dressing`, `/Lighting`). Name actors clearly; use **Actor Tags** to find groups.
- **Naming:** `L_<World>_<Area>`, `DL_<Discipline>_<Area>`, `BP_Checkpoint_A02`.

## 3. Gameplay scripting actors (avoid a giant Level Blueprint)

Build small reusable Blueprints that designers place and configure:

| Actor | Purpose | Key exposed settings |
|---|---|---|
| `BP_Checkpoint` | Save respawn point | ID, activation condition, heal/ammo on activate |
| `BP_EncounterVolume` | Starts and tracks a fight | Encounter data asset, spawn points, wave rules, completion events |
| `BP_SpawnPoint` | Enemy spawn | Enemy type tags, visibility rules, cooldown |
| `BP_TriggerZone` | Generic trigger | Once/repeat, filters, events |
| `BP_Door` / `BP_Gate` | Gated passage | Required key/tag, open/close events, locked state hint |
| `BP_Objective` | Goal marker and logic | Objective ID, text, completion rules |
| `BP_Pickup` | Items/rewards | Data asset, respawn rules |
| `BP_Hazard` | Damage zones/traps | Damage, telegraph time, reset rules |
| `BP_StoryTrigger` | Narrative moments | Sequence/VO asset, one-shot |

- Drive behaviour with **Data Assets** and **Gameplay Tags** (`Gate.Key.Red`, `Encounter.Arena01`).
- Communicate with **Event Dispatchers/Interfaces** (`BPI_Interactable`); avoid hard references to the level.
- Use **Level Sequencer** for cinematic or scripted moments; keep gameplay-critical logic in Blueprints so a skipped cinematic doesn't break progress.
- Keep the Level Blueprint minimal (level-start hooks only).

## 4. Navigation

- **NavMesh Bounds Volume** covers all walkable areas; visualize with the viewport Show → Navigation (or the `P` key) and fix holes.
- **Nav Modifier Volumes** for no-go or cost areas; **Nav Link Proxy** for jumps, drops, ladders.
- Check agent size matches enemies; rebuild navigation after layout changes (and understand dynamic vs static mode for the project).
- Test every enemy type in each arena; AI that can't path is a layout bug.

## 5. Streaming and loading

- Use **World Partition** or **Level Streaming Volumes** to load areas ahead of the player; hide loads in corridors, elevators, doors.
- Use **Data Layers** for state changes and variants instead of duplicating levels.
- **HLOD** for distant geometry; verify transitions in motion.
- Check hitches while moving across cell borders; adjust loading ranges.

## 6. Lighting and atmosphere

- Decide the pipeline early: **Lumen** (dynamic GI, great iteration, higher cost) or **baked** (cheaper, needs lightmap UVs and build time); consider target hardware.
- Set up **Sky Atmosphere, Directional Light, Sky Light, Exponential Height Fog, Post Process Volume** with sensible exposure; use the Light Mixer to manage lights.
- Whitebox lighting pass early (even a simple sun) so readability is tested.
- **Guide with light:** brighter at goals and paths, darker at hazards or dead ends; check the level in motion and in a dark room.
- Lighting scenarios or Data Layers for time-of-day or state changes (where supported).

## 7. Art handoff and dressing

- Keep **gameplay collision** simple and separate from visual meshes; art must not change walkable surfaces without review.
- Use **Nanite** where appropriate for dense static meshes (check platform and mesh support); instance repeated meshes.
- Keep a **kit of modular pieces** matching metrics so art and whitebox are interchangeable.
- Replace whitebox in stages (blockout art → first pass → final), re-testing at each stage.

## 7b. Audio and VFX integration

Ambience via **Audio Volumes**/zones, reverb per space, MetaSound ambience loops, footstep surface types (Physical Materials), music state triggers via encounter events, Niagara for hazards and telegraphs. Add placeholders in whitebox so feedback is part of playtests.

## 8. Optimization checklist

1. Set budgets (frame time, draw calls, memory, streaming) per platform and per area.
2. Check in **worst-case spots** (largest vista, heaviest fight), not the empty corner.
3. Profile with `stat unit`, `stat fps`, `stat scenerendering`, `stat streaming`, `ProfileGPU`, Unreal Insights; use the Shader Complexity and Light Complexity view modes.
4. Reduce: overdraw (foliage, translucency), dynamic lights and shadows, unique materials, actor count, collision complexity, texture memory.
5. Use HLOD, culling, instancing, LODs, streaming distances.
6. Re-test gameplay after optimization (collision and visibility changes can break design).
See `ue-performance-optimization`.

## 9. Debugging and testing tools

- **View modes:** Lit, Unlit, Lighting Only, Wireframe, Detail Lighting, Shader/Light Complexity, Collision.
- **Show flags:** Navigation, Collision, Bounds, Splines.
- **Console (PIE/standalone):** `stat fps`, `stat unit`, `slomo 0.5`, `fly`, `ghost`, `walk`, `god`, `teleport`, `ToggleDebugCamera`, `showdebug AI` (cheats may need to be enabled in the project/build).
- **AI and logic:** Visual Logger, Behavior Tree debugger, Blueprint debugger, Print String (temporary).
- **Build checks:** Map Check (Build → Check for errors), Data Validation, fix up redirectors, resolve lighting/nav warnings.
- **Automation:** Functional Tests (place test actors that walk or assert), automation tests in Session Frontend, simple soak tests (AI plays the level) where supported.

## 10. Testing checklist in Unreal (every build)

Critical path from the start to the end with no softlocks · checkpoints and respawn · save/load mid-level · door and gate states after reload · every encounter completes and cleans up · enemies path correctly · no falling out of the world on any edge · jump gaps are passable and not trivially skippable · camera/collision in tight spots · controller and keyboard · performance in worst-case spot · level streaming boundaries · packaged build check.
