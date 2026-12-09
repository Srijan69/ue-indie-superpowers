# Pipeline and Gates

How a studio takes a level from idea to ship. Use the stage details to plan, to know what to deliver, and to know when a stage is truly finished. In a small team one person plays several roles; the gates still apply.

## Stage details

### 0. Intent and brief
- **Purpose:** decide why this level exists in the game.
- **Do:** write the one-line purpose (learn / feel / do), pillars served, length, tier, mechanics used, entry and exit state, references, constraints (tech, art, schedule).
- **Deliver:** Level brief.
- **Gate:** the user (or creative lead) agrees the purpose and scope.
- **Typical owner (AAA):** Level Design Lead with Creative/Design Director.

### 1. Research and references
- Gather reference levels, screenshots, real places. Do a teardown: space list, beats, timing, sightlines, teaching moments, what to copy in principle and what to avoid.
- **Deliver:** reference board + 5 to 10 written lessons.
- **Gate:** lessons are specific enough to change decisions.

### 2. Paper design
- Flow diagram (bubble diagram), beat sheet with pacing curve, top-down sketch, space inventory, encounter list, secrets and reward plan, LDD.
- **Deliver:** LDD (`templates-and-checklists.md`).
- **Gate (design review):** purpose is clear; teaching plan present; pacing curve has contrast; scope fits the schedule; risks listed.

### 3. Metrics and kit
- Measure from the real character and abilities: capsule, speeds, jump height/distance, mantle/climb limits, camera height, weapon ranges, enemy sizes. Build a **metrics room** and a **whitebox kit** (walls, floors, ramps, stairs, doors, cover pieces on the grid).
- **Deliver:** metrics sheet, kit assets, metrics room map.
- **Gate:** every number was verified in-engine, not assumed.

### 4. Whitebox v1 (layout)
- Block out traversal only: paths, rooms, vertical changes, landmarks, rough scale. No scripting beyond what's needed to move.
- **Deliver:** walkable map.
- **Gate:** the critical path is completable; scale and sightlines read correctly; nobody falls out of the world.

### 5. Whitebox v2 (gameplay)
- Add encounters, spawns, checkpoints, doors/keys, tutorials, pickups, objectives, triggers, placeholder audio/VFX/UI.
- **Deliver:** complete playthrough with placeholders; encounter sheets filled.
- **Gate:** start-to-finish run works with no softlocks.

### 6. Playtest and iterate
- Run playtests (`review-and-playtest.md`). Triage; fix the cause of confusion, not just the symptom. Repeat.
- **Deliver:** reports, fix list, change log.
- **Gate:** playtest targets met (completion rate, time range, confusion points resolved, difficulty curve acceptable).

### 7. Layout and gameplay lock (greenlight)
- Freeze the critical path, space dimensions and encounter structure. After this point, changes need a **change request** (what, why, cost to art/audio/narrative, risk).
- **Gate:** design lead sign-off; art can start.

### 8. Art pass
- Environment art replaces the whitebox: hero assets, kit pieces, set dressing, decals, foliage, materials. Visual language must keep readability (interactables, hazards, paths).
- **Deliver:** dressed level in stages (blockout art → first pass → final).
- **Gate:** playable routes, cover, jump targets and collision still match the locked layout.

### 9. Lighting and atmosphere
- Establish key light, mood, guiding contrast, interior/exterior transitions, fog, post-process; choose Lumen or baked lighting to fit the platform budget.
- **Gate:** the player can read the path in motion; budgets OK.

### 10. Audio, VFX, narrative
- Ambience zones, music states, footsteps/materials, hazard telegraphs, story beats, VO triggers, environmental storytelling props.
- **Gate:** every critical feedback has sound and VFX; narrative beats trigger reliably.

### 11. Optimization and tech
- Profile (`ue-performance-optimization`), HLOD, streaming/Data Layers, culling, Nanite use, shadow and light budget, NavMesh, collision cleanup, memory.
- **Gate:** meets frame-time and memory budgets on target hardware in worst-case areas.

### 12. Polish, QA, content lock
- Bug fixes, sequence-break review, edge cases, controller/keyboard, localization checks, accessibility pass, packaging test.
- **Gate:** no blockers or major bugs; sign-off. Content lock: only blocker fixes after this.

## Milestone mapping

| Project milestone | Level work expected |
|---|---|
| First Playable | One level at stage 4 to 5 (greybox, core mechanic works) |
| Vertical Slice | One level through stage 10 at target quality, packaged |
| Alpha | All levels at stage 5 to 7 (gameplay locked), art in progress |
| Beta | All levels through stage 10; optimization under way |
| Release candidate / Gold | All levels at stage 12 |

## Change control

After a lock, use this note for any change:
```
Change request: <level> <what changes>
Reason: <playtest data / bug / design>
Impact: art __ days, lighting __, audio __, scripting __, QA __
Risk: ...
Decision: approved / deferred / rejected (by whom)
```

## Handoffs

| To | Give them |
|---|---|
| Art | Locked whitebox, metrics, gameplay-critical list (paths, cover, jump targets), readability rules, reference board, art budget per area |
| Lighting | Path and landmark list, mood notes per beat, gameplay-critical lighting (safe rooms, dangers), performance budget |
| Audio | Zone map, encounter list, key moments, hazards, music state triggers |
| Narrative | Beat sheet, trigger volumes, prop placement locations, VO moments, objective texts |
| Engineering/Tech | Special mechanics list, scripting needs, perf concerns, streaming plan |
| QA | Critical path, optional content, known sequence breaks, test checklist, acceptance tests |
| Production | Stage status, risks, schedule, cut list |

## Collaboration in Unreal

- **One File Per Actor** (with World Partition) reduces merge conflicts; still agree who edits which area.
- Use **Data Layers** per discipline (Layout, Gameplay, Art, Lighting, Audio) so people can work and toggle without touching each other's actors.
- Keep a **level ownership list** and check-out rules for binary maps.
- Name levels and layers consistently (`L_<World>_<Area>`, `DL_<Discipline>_<Area>`).
- Commit whitebox milestones; tag each lock in source control.

## Review cadence

- **Daily/standup** whitebox check-in (indie: weekly).
- **Weekly design review:** 5-minute guided walkthrough, 3 things that work, 3 concerns, decisions and owners.
- **Milestone greenlight reviews** at stages 2, 7, 9 and 12.
- Keep decisions in the LDD changelog.

## Starting time split (adapt to the project)

Paper design ~10%, metrics and kit ~5%, whitebox ~25%, playtest and iteration ~20%, art ~20%, lighting/audio/VFX ~10%, optimization and polish ~10%. If whitebox plus iteration is under ~40%, the level will likely be fixed late and expensively.

## Level risk register (starter)

Scope too large for schedule · mechanic not proven in whitebox · late layout changes after art started · performance in worst-case area unknown · teaching missing for new mechanic · single point of failure (one person owns the level) · uncertain tech (streaming, new feature).
