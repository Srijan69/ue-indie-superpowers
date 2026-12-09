# Templates and Checklists

Copy, fill in, save under `Docs/levels/<level-name>/`. No placeholders left unfilled: decide, or list under Open Questions.

---

## 1. Level brief (half page, all tiers)

```
Level: <name>            Tier: Solo / AA / AAA        Owner: <who>
Purpose (one line): The player learns __, feels __, and does __.
Pillars served: __
Position in game: before __, after __. Entry state: __ (abilities, health, items). Exit state: __
Length target: __ minutes (first time), __ (experienced)
Mechanics used: new __ / reused __
Setting and mood: __
References: __
Constraints: tech __, art __, schedule __
Risks: __
Success looks like (playtest targets): __
```

---

## 2. Full Level Design Document (LDD) for AA / AAA

1. **Overview:** purpose, pillars, experience goals, length, tier, milestone.
2. **Story context:** where the level sits in the narrative; objectives; key characters and moments.
3. **Player state:** abilities, resources, tools available; difficulty target.
4. **Reference and teardown:** what we learned; what we avoid.
5. **Layout:** top-down map, critical path, optional branches, gating graph, loops, shortcuts, landmark list, districts.
6. **Flow and pacing:** beat sheet with intensity curve (see below), expected durations, rest beats.
7. **Teaching plan:** each mechanic's Teach/Test/Twist/Combine/Master placement.
8. **Space inventory:** every room/arena/vista: purpose, size, key features, sightlines.
9. **Encounters:** one encounter sheet per fight (see below); budget table; enemy introduction order.
10. **Objects and rewards:** pickups, secrets, collectibles, optional content with locations and rules.
11. **Scripting and systems:** triggers, doors, checkpoints, objectives, state variables, tags/data assets used.
12. **AI and navigation notes:** patrol routes, cover points, nav links, special behaviours.
13. **Narrative and environmental storytelling:** beats, props, VO triggers, readable story moments.
14. **Art direction handoff:** mood, materials, palette, visual language, hero spaces, landmark silhouettes.
15. **Lighting plan:** key light per beat, guiding contrast, time of day, special lighting moments.
16. **Audio plan:** ambience zones, music states, key stingers, hazard sounds.
17. **Technical plan:** streaming layout, Data Layers, performance budget per area, memory, special tech needs.
18. **Accessibility notes.**
19. **QA plan:** critical path tests, edge-case list, known sequence breaks, acceptance tests.
20. **Schedule and gates:** stage dates, owners, locks, reviews.
21. **Risks and open questions.**
22. **Changelog:** date, change, reason, impact.

---

## 3. Executable LDD (for handing the level to an AI builder or another developer)

Use this when someone or something must **build the level from the document alone**. Be explicit and measurable.

```
LEVEL: <name>   ENGINE: Unreal Engine 5.x   MAP: /Game/<Project>/Levels/L_<Name>
UNITS: centimeters. UP = +Z. ORIGIN: player start at (0,0,0), facing +X. GRID: 50 cm.

METRICS (verified): capsule R __ H __ | walk __ run __ | jump height __ distance __ |
 min corridor width __ | door W __ H __ | low cover __ high cover __ | step height __ | max gap __

OVERVIEW: <purpose, mood, length, critical path in one sentence>

SPACES (in critical-path order):
 S01 "<name>"  type: <corridor/room/arena/vista>  purpose: <teach X>
   bounds: min(x,y,z) -> max(x,y,z) (cm)   floor z: __   ceiling z: __
   entrances: <from S00 at (x,y,z) width __>   exits: <to S02 at (x,y,z) width __>
   features: <cover pieces with positions/heights, stairs, platforms, landmarks>
   sightlines: <what is visible from where, intended reveals>
   lighting (whitebox): <key light direction/colour/intensity>
   gameplay: <enemies, pickups, triggers with positions>
   success condition / next gate: <...>
 S02 ...

GATING: <graph: S05 door requires Key.Red found in S03>
ENCOUNTERS: <ids with enemies, counts, spawn points, trigger, completion event>
CHECKPOINTS: <positions>
OBJECTIVES: <ids and texts>
SCRIPTING TABLE: | Trigger | Condition | Action | Once? |
DATA / TAGS: <data assets, gameplay tags to create>
NAVIGATION: <NavMesh bounds, nav links needed>
COLOUR CODE (whitebox): path blue, danger red, interact yellow, cover grey
BUILD ORDER: <S01 → S02 → ... with verification step after each>
ACCEPTANCE TESTS:
  1. From start, a player can reach the end without softlock (PIE test).
  2. Every jump gap is passable with default movement.
  3. Every encounter completes and cleans up.
  4. NavMesh covers all enemy areas.
  5. Frame time < __ ms in worst-case area.
OUT OF SCOPE: <art, final audio, ...>
OPEN QUESTIONS: <...>
```

Tips: use relative dimensions only if you also state a reference size; give coordinates for key points, not every object; include at least one sketch (ASCII or described top-down); state what the builder may decide and what it must ask about.

---

## 4. Metrics sheet

```
CHARACTER (verify in project; Unreal Mannequin template values are typically capsule radius 34 cm, half-height 88 cm)
 Capsule radius __ | half height __ | eye height __ | crouch height __
MOVEMENT (measure in PIE)
 Walk speed __ | run/sprint __ | crouch __ | acceleration feel __
 Jump: max height __ | max horizontal distance (running) __ | standing __ | with abilities (double jump, dash) __
 Mantle/vault max height __ | step height __ | max walkable slope __°
SAFE DESIGN VALUES (apply margins; gaps should be ~70-80% of the max jump distance)
 Min corridor width __ | comfortable corridor width __ | door W __ H __
 Low cover (crouch) __ | high cover (stand) __ | window/vault sill __
 Ladder spacing __ | stair step __ x __
CAMERA
 Third-person arm length __ | min clearance for camera __ | FOV __
COMBAT RANGES
 Melee __ | pistol effective __ | rifle __ | enemy aggro/vision __ | typical engagement distance __
GRID
 Room grid __ | detail grid __ | rotation snap __
```
Always confirm by walking the metrics room in PIE and keeping the sheet updated if abilities change.

---

## 5. Beat sheet

| Beat | Name | Type | Space | Intensity (1-10) | Duration | What the player does | What the player learns/feels | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | Arrival | Traversal | S01 | 2 | 1:00 | Walk, look around | Controls, mood | Safe space |
| 2 | First threat | Combat (teach) | S02 | 4 | 1:30 | Fight 2 grunts | Core attack | Telegraph clear |

Check: contrast in intensity, rest after peaks, variety of beat types, climax near the end, each beat ties to a purpose.

---

## 6. Encounter sheet

```
Encounter ID: ENC_A02          Beat: __       Type: ambush/arena/set piece/boss
Purpose: <what it tests or teaches>
Space: <size, cover list, flank routes, vertical layers, entry/exit>
Enemies: <type x count, role, spawn points, spawn timing/waves>
Threat budget: __ / __ (level budget)
Player tools available: <weapons, abilities, pickups, environment>
Telegraphs and fairness: <how the player knows what's coming>
Win / fail / checkpoint: <conditions and where respawn is>
Rewards: <drops, access, story>
Intended player options (at least 3): __
Tuning knobs: <health, damage, spawn delay, tokens, ammo>
Playtest notes: <date, result, change>
```

---

## 7. Gate checklists

**Stage 2: Design review**
- [ ] Purpose line and pillars clear
- [ ] Teaching plan for every new mechanic
- [ ] Pacing curve has contrast and rest
- [ ] Flow diagram and gating graph without deadlocks
- [ ] Encounter list with budgets
- [ ] Scope fits schedule; risks listed

**Stage 4/5: Whitebox ready for playtest**
- [ ] Metrics verified; grid respected
- [ ] Critical path completable; no falling out of the world
- [ ] Landmarks visible from decision points
- [ ] Encounters work; enemies path; checkpoints save
- [ ] Placeholder feedback (audio/VFX/UI) present
- [ ] Controller and keyboard tested

**Stage 7: Layout and gameplay lock**
- [ ] Playtest targets met (see playtest doc)
- [ ] No known softlocks or blockers
- [ ] Gameplay-critical list sent to art (paths, cover, jump targets, triggers)
- [ ] Sign-off recorded; change-request process active

**Stage 9: Lighting**
- [ ] Path readable in motion; goals and hazards clear
- [ ] Safe/dangerous areas communicated
- [ ] Budget OK in worst-case areas

**Stage 12: Ship**
- [ ] No blocker/major bugs; sequence breaks reviewed
- [ ] Performance targets met in packaged build
- [ ] Save/load, streaming, checkpoints, localization, accessibility checked
- [ ] Final sign-off and content lock tagged in source control

---

## 8. Art / lighting / audio handoff doc (one page each)

```
Level: __   Locked on: __   Source control tag: __
Gameplay-critical (must not change): paths, widths, cover heights, jump gaps, trigger volumes, sightlines at __
Visual language rules: __
Mood and references per area: __
Hero spaces / landmarks: __
Budgets: triangles/draw calls/lights/memory per area: __
Contacts and review schedule: __
```

---

## 9. Level budget sheet

```
Target platform & frame time: __
Per area: max dynamic lights __ | unique materials __ | draw calls __ | texture memory __ | actors __
Streaming: cell size __ | loading range __ | max simultaneous loaded cells __
AI: max active enemies __ | nav complexity notes __
Content: encounters __ | optional areas __ | collectibles __
Time: estimated hours per stage __ (see pipeline split)
```
