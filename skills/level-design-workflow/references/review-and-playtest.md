# Review and Playtest

Reviews and playtests are how a level becomes good. Inspect the real level first, then judge.

## 1. Review procedure

1. Get the brief and intent (what is this level supposed to do?).
2. Inspect via MCP: map list, actors, volumes, NavMesh, collision, lighting setup, streaming layout.
3. Walk the critical path in PIE if available (otherwise give manual steps and mark findings "unverified").
4. Score the rubric. Find evidence for each score (a location, a number).
5. Report prioritized issues with concrete fixes.

## 2. Rubric (score 1 to 5, with evidence)

| Category | Question | 5 means |
|---|---|---|
| Intent | Is the purpose clear and served by every space? | Every space has a job |
| Clarity / navigation | Can a new player find the way? | Landmarks and leading lines make the path obvious |
| Flow | Does movement feel natural and continuous? | No dead ends or stalls except intentional |
| Pacing | Does intensity vary with contrast and rest? | Strong curve, memorable peak |
| Teaching | Are mechanics taught safely then tested? | Teach-Test-Twist is clear |
| Encounters | Are fights spatially interesting and fair? | 3+ options per arena, readable telegraphs |
| Fairness and difficulty | Are failures understood and recoverable? | Fast retry, fair checkpoints |
| Exploration and reward | Does curiosity pay off? | Meaningful, visible, safe-to-find rewards |
| Readability | Can the player tell paths, hazards and interactables apart? | Visual language is consistent |
| Narrative in space | Does the environment tell its story? | Clear beats, discoverable details |
| Technical health | NavMesh, collision, streaming, performance OK? | Meets budgets, no softlocks |
| Accessibility | Can a broad range of players enjoy it? | Redundant cues, adjustable difficulty/help |
| Polish | Feedback, audio, VFX, camera, edge cases? | Consistent and bug-free |

Total and top three strengths/weaknesses go in the summary.

## 3. Severity

- **Blocker:** softlock, can't progress, crash, save corruption, falls out of the world on the critical path.
- **Important:** unclear path, unfair spike, major bug, serious performance issue, broken teaching.
- **Nice to have:** polish, small cleanup, extra detail.

## 4. Playtest protocol

**Prepare:** a build (or PIE session), a test script (2 to 3 goals, no hints), a note sheet, optional screen/input recording, a way to log deaths and times.

**Run:**
1. Choose 3 to 5 fresh players per round (not the designers); include different skill levels.
2. Say only: "Play as you normally would; talk out loud if you can." Don't help unless they're stuck for minutes or hit a blocker.
3. Observe silently: where they look, hesitate, backtrack, die, miss rewards, misread signs, get bored.
4. Afterwards ask: What was your goal? Where were you confused? Best moment? Worst moment? What would you change?

**Measure:**
- Completion rate and time per section vs target
- Deaths per encounter and death locations (heatmap or list)
- Where players stop or get lost
- Ammo/health state entering each encounter
- Optional content found %

**Targets (set per project; examples to start):**
- 80% or more of testers complete without help
- Time within ±25% of expected
- No area where more than ~30% of testers get lost
- No encounter that stops more than 1 in 5 testers for several attempts (unless it's a boss)

**After the session:** group notes by cause, fix the cause rather than the symptom, retest the fix, log changes in the LDD changelog.

## 5. Issue catalog (symptom, likely causes, fixes)

| Symptom | Likely causes | Fixes |
|---|---|---|
| Players get lost | Weak landmarks, symmetrical spaces, no leading lines, lighting flat | Add a weenie, change colour/material identity per district, add light and path cues, breadcrumbs |
| Players skip content | Optional route unclear, reward not visible | Show the prize, add a clear threshold, tie to critical path moment |
| Boring corridor | No variation, no tension or reward | Add compression-release, set dressing story, small encounters, changes in height/light |
| Unfair ambush | No telegraph, no sightline, spawn behind player | Show a cue (audio/light), give a retreat route, spawn off-view with entrance |
| Difficulty spike | New enemy + scarce resource + far checkpoint | Spread introduction, add a checkpoint, give resources, lower budget |
| Fight is dull | Flat arena, no options, enemies similar | Add vertical layers, flank routes, mix enemy roles, vary cover |
| Players cheese the fight | Safe spot out of enemy reach, AI can't path | Add pressure (ranged enemies), fix NavMesh, close exploit, or accept and design around it |
| Sequence break | Missing gate, loose geometry, ability exploit | Add soft gates or accept if harmless; fix collision |
| Players ignore pickups | Not visible, no clear value | Lighting, silhouette, audio cue, place on the player's path |
| Camera trouble in tight spaces | Spring arm collisions | Widen space, adjust camera collision/probe size, add camera modifiers |
| Frame drops in a vista | Draw calls/overdraw/shadows | See `ue-performance-optimization`; HLOD, culling, lighting simplification |
| Level feels too long/short | Beat durations off | Adjust beat sheet; add or remove rest/traversal beats |

## 6. Review report format

```
Level: __   Stage: __   Tier: __   Build/version: __
Verdict: <ready for next gate? yes/no, with reason>
Scores: Intent _, Clarity _, Flow _, Pacing _, Teaching _, Encounters _, Fairness _, Exploration _, Readability _, Narrative _, Tech _, Accessibility _, Polish _
What works: 3 specific strengths
Blockers: ...
Important: ...
Nice to have: ...
Evidence and locations: <coordinates / actor names / screenshots>
Recommended next step: ...
Unverified: ...
```

Be specific, direct and kind: praise what's working, explain why each problem matters to the player, and propose a fix.
