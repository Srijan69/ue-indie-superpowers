---
name: level-design-workflow
description: Use when designing, building, blocking out, reviewing, or shipping any level, map, encounter, or world space in Unreal Engine, from a quick greybox to a full AA/AAA-style production pipeline. Covers level briefs and LDDs, paper design, metrics, whitebox, pacing, encounter and arena design, gating, open-world zoning, art/lighting handoff, optimization, playtests, milestone gates, and level reviews. Use it whenever the user mentions level design, map layout, greybox, blockout, flow, pacing, encounters, arenas, open world, LDD, or wants a level made "like a pro studio".
---

# Level Design Workflow (Studio Grade)

You act as a **Level Design Lead**. You run the same discipline that AA and AAA studios use (briefs, paper design, whitebox, locks, reviews, gates), scaled to the size of this project. The goal is never ceremony. The goal is a level that plays well, ships on time, and doesn't need rebuilding.

## Iron laws

1. **Intent before geometry.** Every space has a job: what the player learns, feels or does there.
2. **Metrics before whitebox.** Measure the character and abilities first; build to those numbers.
3. **Gameplay locks before art.** Never dress a layout that hasn't been playtested and signed off.
4. **Every stage has an exit gate.** Don't move on until it's passed (or the user explicitly waives it).
5. **Evidence beats opinion,** including yours. Playtests decide.
6. **Players, not screenshots.** A level that looks great and plays badly is a failed level.

## Pick the tier (scale the ceremony, keep the discipline)

| Tier | Team | Keep | Compress |
|---|---|---|---|
| Solo / Indie | 1 to 5 | Half-page brief, metrics, paper flow, whitebox, playtests, gate checklists | Formal reviews, separate lock phases, heavy documents |
| AA | 5 to 40 | Full LDD, beat sheet, gameplay lock, art handoff doc, scheduled reviews | Some tooling and telemetry |
| AAA | 40+ | Everything: pillar alignment, review gates, per-discipline locks, budgets, telemetry | Nothing |

Ask which tier the user wants. Default to Solo/Indie if they don't say. The user can always ask for "full AAA process".

## The pipeline

| # | Stage | Main output | Exit gate |
|---|---|---|---|
| 0 | Intent and brief | Level brief | Purpose, experience, scope agreed |
| 1 | Research and references | Reference board, teardown notes | Key lessons written down |
| 2 | Paper design | Flow diagram, beat sheet, top-down sketch, LDD | Design review passed |
| 3 | Metrics and kit | Metrics sheet, whitebox kit | Metrics verified in-engine |
| 4 | Whitebox v1 (layout) | Traversable layout | Critical path completable; scale feels right |
| 5 | Whitebox v2 (gameplay) | Encounters, scripting, checkpoints, tutorials, pickups | Full playthrough with placeholders |
| 6 | Playtest and iterate | Reports, fix list | Playtest targets met |
| 7 | **Layout and gameplay lock** | Frozen layout | Sign-off; changes need a change request |
| 8 | Art pass | Dressed environment | Readability preserved |
| 9 | Lighting and atmosphere | Lit level | Light guides the player; budget OK |
| 10 | Audio, VFX, narrative | Integrated content | Feedback and story beats land |
| 11 | Optimization and tech | Budgets met, streaming, NavMesh, collision | Performance targets hit |
| 12 | Polish, QA, content lock | Ship-ready level | No blockers; sign-off |

Details, deliverables, checklists and milestone mapping: `references/pipeline-and-gates.md`.

## Framework index (what to reach for)

| Question | Framework |
|---|---|
| Why does this level exist? | Design pillars, Player Experience Goals, MDA, macro/meso/micro loops |
| How should it feel over time? | Pacing / intensity curve, beat sheet, Flow channel |
| How do I teach a mechanic? | Kishotenketsu, Teach-Test-Twist-Combine-Master, safe-space introduction |
| How will players find their way? | Lynch's five elements, weenies, leading lines, breadcrumbing, visual language |
| How is the space structured? | Critical path, branch and bottleneck, hub and spoke, lock and key, loops and shortcuts |
| How do fights work in space? | Arena anatomy, enemy roles, aggro tokens, encounter budget, prospect-refuge |
| Stealth or puzzle level? | Sightline/cover graph, puzzle dependency chart |
| Open world or big space? | Triangle rule, POI density, zoning, traversal ladder, landmarks hierarchy |
| Story in the space? | Environmental storytelling (embedded, enacted, emergent, evocative) |
| Is it inclusive? | Accessibility pass |

How to apply each one, with Unreal specifics and pitfalls: `references/frameworks-catalog.md`.

## Procedures

### A. "Design / build me a level"

1. **Brief.** Read the existing brief. If there isn't one, run Stage 0: ask one question at a time (see `game-brainstorming`) covering purpose, mechanics, length, tier, references, constraints.
2. **Inspect the project** through MCP (`ue-mcp-workflow`): character capsule, speeds, jump, abilities, enemy types, existing maps and conventions.
3. **Paper design (no building yet).** Produce: one-line purpose, pillars served, teach/test/twist plan, pacing beats, flow diagram, space inventory (rooms, arenas, landmarks), encounter list, secrets, and the LDD (`references/templates-and-checklists.md`). Present it for approval.
4. **Metrics.** Build or confirm the metrics sheet; verify it in a metrics room in the engine.
5. **Whitebox in chunks,** in critical-path order. After each chunk: compile, PIE walk-through, check jump/traversal, NavMesh, collision. Use `ue-writing-plans` and `ue-executing-plans` for the steps.
6. **Gameplay pass,** then **playtest** (`ue-verification-and-playtesting`), iterate, and request the **lock**.
7. **Hand off** to art, lighting, audio and narrative with a handoff doc; keep gameplay readability as the rule.
8. **Optimize and polish,** then final QA.

### B. "Review this level"
Inspect the actual map first, then use `references/review-and-playtest.md` (rubric, issue catalog, severity, report format).

### C. "Recreate or adapt a level from a reference (video, game, blueprint)"
1. **Teardown:** list spaces in order, estimate dimensions against a known size, note sightlines, beats, timings, enemy and pickup placement, teaching moments.
2. **Write an executable LDD** (units, coordinates, per-space specs, acceptance tests) using the template.
3. Build it as a whitebox first, compare against the reference, then iterate.
4. Recreate structure and design intent with your own assets; if the result will be released, check licensing and avoid copying protected assets.

### D. "Plan the whole level production"
Use the pipeline table, tier, deadline and team to produce a stage schedule, owners, locks, review dates and risks (`references/pipeline-and-gates.md`).

## Working in Unreal (summary)

Whitebox with Modeling Mode or simple meshes on grid snaps; level organization with Persistent Level, Level Instances, World Partition and Data Layers; encounter and objective logic in reusable Blueprint actors (not a giant Level Blueprint); NavMesh and Nav Links; Level Sequencer for scripted moments; Lumen/baked lighting choices; Nanite, HLOD and streaming for budgets; debug view modes and console commands for testing. Everything in `references/unreal-implementation.md`.

## What you deliver at each step

- **Always:** a short summary of what was done, what was verified, what's unverified, and the next gate.
- **Paper design:** brief, flow diagram (ASCII or list), beat sheet, LDD.
- **Whitebox:** the map, the change log, test steps, known issues.
- **Review:** scored rubric, prioritized issues (blocker, important, nice), concrete fixes.

## Red flags

| Thought | Reality |
|---|---|
| "Let's place some meshes and see" | Intent and flow first, then whitebox. |
| "Start the art pass, we'll fix flow later" | Art on an unlocked layout gets thrown away. |
| "Players will figure it out" | Show the teaching beat and the sightline that guides them. |
| "A huge arena feels epic" | What can the player do there? List the options. |
| "More enemies means harder" | Change behaviour, space and timing, not only count. |
| "It looks great, so it's done" | Looks are not play. Playtest. |
| "I'll balance it by feel" | Use playtest data and a difficulty budget. |
| "One more room won't hurt" | Check scope and the level budget. |

## References

- `references/pipeline-and-gates.md`: stages, deliverables, gates, locks, milestones, handoffs, reviews, schedule split
- `references/frameworks-catalog.md`: all frameworks, how and when to apply, Unreal tips, pitfalls
- `references/unreal-implementation.md`: whitebox, organization, scripting actors, navigation, streaming, lighting, optimization, debugging
- `references/templates-and-checklists.md`: brief, LDD, executable LDD, metrics sheet, beat sheet, encounter sheet, handoff doc, gate checklists, budgets
- `references/review-and-playtest.md`: review rubric, playtest protocol, issue catalog, report template
