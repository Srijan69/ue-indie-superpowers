# Frameworks Catalog

Each entry: **what it is**, **when to use**, **how to apply**, **in Unreal**, **pitfall**. Combine them; no level uses only one.

---

## Part 1: Purpose and structure of experience

### 1. Design pillars and Player Experience Goals
- **What:** 3 to 5 statements that define the game ("fast and fluid", "tense survival"). Player Experience Goals say what the player should feel in this level.
- **Use:** Stage 0, and to settle any argument.
- **Apply:** write the goal in the brief as "The player should feel ___ when ___". Test every space against a pillar; cut spaces that serve none.
- **Pitfall:** pillars so vague nothing is excluded.

### 2. MDA (Mechanics, Dynamics, Aesthetics)
- **What:** designers control mechanics; players experience dynamics; the result is aesthetics (feelings).
- **Use:** working backwards from the feeling you want to the space you build.
- **Apply:** "Want: tension (aesthetic). Dynamic: scarce resources + flanking enemies. Mechanics/space: few pickups, open arena with side routes."

### 3. Macro / meso / micro loops
- **What:** micro = moment to moment (shoot, dodge); meso = encounter or room loop; macro = level or game loop (explore, fight, upgrade).
- **Apply:** make sure the level contains a complete meso loop (enter → challenge → reward → move on) and serves the macro loop.

### 4. Flow channel (Csikszentmihalyi)
- **What:** the player stays engaged when challenge matches skill; too hard causes anxiety, too easy causes boredom.
- **Apply:** plot expected skill vs challenge across the level; introduce challenge slightly ahead of the learned skill, then rest.
- **Pitfall:** designing for your own mastery; test with fresh players.

### 5. Pacing / intensity curve and beat sheet
- **What:** a graph of intensity over time. A common cycle (popularized by the AI Director in Left 4 Dead): **build-up → sustain peak → peak fade → relax**.
- **Apply:** write a beat sheet (see templates), mark each beat's intensity 1 to 10 and duration. Ensure contrast: quiet before loud, rest after peak, a climax near the end, variation in beat types (combat, traversal, puzzle, story, exploration).
- **Unreal:** mirror the beats in level sections and trigger volumes; Level Sequencer for scripted peaks.
- **Pitfall:** flat intensity, or three peaks in a row.

### 6. Kishotenketsu (Ki-Sho-Ten-Ketsu)
- **What:** four-act structure common in Nintendo-style design: **Ki** introduce, **Sho** develop, **Ten** twist, **Ketsu** conclude. No conflict required.
- **Apply:** build a mechanic section as: safe introduction → variations → unexpected twist → a short conclusion that shows mastery.

### 7. Teach, Test, Twist, Combine, Master
- **What:** a learning ladder for each mechanic.
- **Apply:** 1) **Teach** in a safe space with no penalty; 2) **Test** once with mild stakes; 3) **Twist** a new condition; 4) **Combine** with another mechanic; 5) **Master** with a climactic challenge. Teach by doing, not by text.
- **Pitfall:** skipping Teach, or teaching and testing in the same space with a punishing fail state.

---

## Part 2: Navigation and readability

### 8. Lynch's five elements (The Image of the City)
- **What:** players build a mental map from **Paths, Edges, Districts, Nodes, Landmarks**.
- **Apply:** paths = routes (corridors, roads); edges = boundaries (cliffs, walls, water); districts = areas with a distinct identity (colour, material, sound); nodes = junctions and hubs; landmarks = memorable orientation points.
- **Check:** can a player describe where they are using these five? If not, add identity.

### 9. Weenies, leading lines, breadcrumbing
- **Weenie:** a visible landmark that draws the player toward a goal (a tower, a glowing structure).
- **Leading lines:** architecture, roads, rails, rivers and light that point to the path.
- **Breadcrumbing:** a trail of small rewards (pickups, ammo, lights, props) that confirms "you're on the right track".
- **Unreal:** place landmarks along the critical path with sightlines (check from player eye height in PIE). Use light, colour and contrast: bright draws, silhouettes read.
- **Pitfall:** landmark hidden by geometry; breadcrumb pointing the wrong way.

### 10. Visual language and affordance
- **What:** consistent rules for what is climbable, interactable, dangerous or a path (colour, shape, material, light, motion). Many studios use a consistent highlight paint or colour (for example yellow) for traversable edges.
- **Apply:** write a one-page visual language sheet and use it in whitebox colours too (blue = path, red = danger, yellow = interact).
- **Pitfall:** inconsistent use that trains the player to ignore signals.

### 11. Prospect-Refuge, compression and release, sightlines
- **Prospect-refuge (Appleton):** people feel comfortable in places where they can see without being seen.
- **Compression/release:** tight spaces build tension, big spaces relieve or expose.
- **Sightlines:** control what the player can see, from where, and when (reveals).
- **Apply:** use compression before a reveal; give refuge spots before big fights; design the first view of a new area as a composed shot (vista) with the goal in it.
- **Pitfall:** accidental long sightlines that spoil surprises or break stealth.

---

## Part 3: Level structure

### 12. Critical (golden) path, optional branches, rewards
- **Apply:** define the one path every player takes (the critical path), then the optional branches with rewards. The critical path must be obvious and fair; branches should reward curiosity and rejoin the main route.

### 13. Branch and bottleneck, hub and spoke, linear, open
- **Linear with branches:** corridor-based, strong pacing control.
- **Branch and bottleneck:** open areas that funnel to key beats (set pieces, bosses).
- **Hub and spoke:** a central safe hub with spokes to challenges; good for non-linear progression.
- **Open:** player-driven; needs landmarks, zoning and clear goals.
- **Choose by:** how much pacing control you need and how much exploration the game promises.

### 14. Lock and key, gating, ability gates
- **Hard gate:** needs a key/ability; **soft gate:** difficulty or knowledge barrier.
- **Apply:** draw a **gating graph**: areas as nodes, keys as edges. Check for deadlocks (key behind its own lock), sequence breaks, and backtracking cost. Show locked doors early so players remember them.
- **Unreal:** gate state in Gameplay Tags or a Data Asset; doors/triggers read it.

### 15. Loops and shortcuts
- **What:** routes that circle back to earlier spaces, often opening a shortcut after a hard stretch.
- **Apply:** let players unlock a shortcut near a checkpoint so repeated attempts feel fair. Link vertical and horizontal space so the world feels connected.

### 16. Puzzle dependency chart (Ron Gilbert)
- **What:** a graph of puzzle steps and what each depends on.
- **Apply:** map dependencies; check there are enough parallel paths so players aren't stuck on one; give hints through the environment; avoid red-herring overload.

---

## Part 4: Combat, stealth and challenge

### 17. Arena anatomy
- **Parts:** entry, staging area, cover (high/low), flank routes, vertical layers, power positions, escape/retreat, exit.
- **Apply:** every arena gives the player at least **three meaningful options** (engage, flank, retreat, use environment). Place cover at varied ranges so each weapon has a role. Provide a rest/ammo spot after.
- **Unreal:** mark arenas with `BP_EncounterVolume`; test NavMesh for enemy movement; test line-of-sight in PIE.
- **Pitfall:** a flat open box with random cover; one-dimensional arenas.

### 18. Enemy roles and the rock-paper-scissors mix
- **Roles:** rusher/melee, ranged, tank, flanker, support, controller, sniper/artillery.
- **Apply:** mix roles so no single player strategy beats all; each role pressures a different player resource or position. Introduce roles one at a time (Teach–Test–Twist).
- **Pitfall:** only more health bars; same behaviour reskinned.

### 19. Aggro tokens, spawn logic and encounter director
- **Apply:** limit simultaneous attackers (for example 1 to 3 attack tokens), stagger attacks, spawn out of sight or with a visible entrance, keep a "kill zone" and a "staging zone".
- **Unreal:** a manager Blueprint grants tokens; encounter volumes handle waves.

### 20. Encounter budget and difficulty
- **What:** assign **threat points** to enemies and hazards, then set a budget per encounter and per level, rising with the intensity curve.
- **Apply:** Example: grunt 1, ranged 2, tank 4; arena budget 10 for early game, 18 for late. Tune from playtest data.
- **Also tune:** reaction time, damage, health, ammo, healing, checkpoint distance.
- **Pitfall:** difficulty spikes from new threat plus scarce resources plus far checkpoint at once.

### 21. Encounter types
- **Skirmish** (small, short), **ambush** (surprise, needs a telegraph), **arena** (planned fight), **set piece** (scripted spectacle), **horde** (waves), **boss** (phases and learnable patterns), **mini-boss**. Vary types across the level; follow big types with rest.

### 22. Stealth framework
- **Apply:** build a **sightline and cover graph**: guard patrol routes, vision cones, shadows, hiding places, distractions, escape routes. Each stealth room needs at least two solutions (sneak, distract, fight).
- **Unreal:** debug AI perception, line-of-sight draw, and NavMesh for patrols.

### 23. Risk and reward, choice architecture
- **Apply:** put better rewards behind visible risk; make the choice readable (the player sees the risk and the prize). Use short decisions (left or right, safe or fast) to create player agency. Make the optimal choice non-obvious but fair.

---

## Part 5: Big spaces and story

### 24. Open-world design: triangle rule, POI density, zoning, traversal ladder
- **Triangle rule:** shape terrain in triangles, small ones that hide and reveal, larger ones for landmarks (popularized by Breath of the Wild design talks).
- **POI density:** plan interesting things within a short travel time of each other (set a travel-time target, such as roughly 30 to 60 seconds between points of interest, and tune it).
- **Zoning:** difficulty and identity zones with clear transitions; a recommended-level or threat indicator.
- **Traversal ladder:** unlock faster/more capable movement as the world opens; keep the world's scale matched to the movement speed.
- **Landmarks hierarchy:** one world-scale landmark, region-scale landmarks, and local ones.
- **Unreal:** World Partition cell size and streaming distance, HLOD for distant views, Data Layers for variants.
- **Pitfall:** empty space between points, or POIs that all repeat the same activity.

### 25. Environmental storytelling (Jenkins' four spatial story types)
- **Evocative spaces** (recall a known world), **enacted** (player actions reveal story), **embedded** (clues placed in the world), **emergent** (systems create stories).
- **Apply:** tell a story with props, staging and light; make each room imply an event; reward attention with discoveries; keep critical story beats unmissable.
- **Pitfall:** lore hidden where players never look; props that contradict gameplay.

### 26. Safe space and recovery design
- **Apply:** place calm spaces (save point, rest room, vista) after high intensity; make them readable as safe through light and sound; use them to deliver story and teaching.

### 27. Accessibility pass for levels
- **Apply:** don't rely on colour alone for critical info; allow enough time for key puzzles/QTE alternatives; provide audio and visual cues together; avoid extreme flashing; keep navigation help available (waypoint/compass option); consider remapping and difficulty options affecting the level (checkpoint frequency, enemy aggression).

### 28. Metrics and whitebox standards
- **What:** the numerical rulebook of the level (see `templates-and-checklists.md`). Studios keep a metrics doc so every level fits the same character.
- **Apply:** use grid-aligned dimensions, minimum corridor width, door height, cover height, step height, gap and jump distances with safety margin, vault/climb heights, vision ranges. Test each in PIE, not by calculation alone.
