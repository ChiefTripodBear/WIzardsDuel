# Refactor plan: off Unity, onto a new framework

## Why move

- The archived projects target Unity 2018.1 and 2018.3. They depend on Bolt (visual scripting, which was
  removed from the repo and has to be reimported) and on Anima2D (a deprecated rigging plugin).
- They were turn-based mobile designs: simultaneous phases, sliders and UI buttons. The real-time fighting
  game needs a different core: a fixed-step simulation, a frame-precise input buffer and hitboxes.
- The other active games in the studio don't use Unity, so the tooling and shared libraries are elsewhere.

There's little code worth porting. The **ideas** carry over (see the table at the end of this file).

## What the framework must support

A fighting game is decided by its simulation, so these requirements come first:

1. **A deterministic fixed-step simulation** (60 Hz), separate from rendering. This makes replays possible,
   enables rollback netcode later, and lets tests run with no window.
2. **Frame-precise input**: an input buffer, chord windows, measuring how long buttons are held, and the
   stick direction at the moment a button is released.
3. **Headless tests with scripted input**: feed frame-by-frame input and check the result. For example,
   "hold Wall + Fire for 40 frames and release with the stick up, then check the mana spent and that a
   rain-of-fire object exists".
4. **2D rendering with good particles and VFX**. The game is mostly particles.
5. **Data-driven content**: forms, elements, reactions and talismans written as JSON or a similar format,
   with checks that the files are valid.
6. **A workflow agents can work in**: plain text files, a command-line build, and screenshots/captures for
   visual checks.

## Candidates (framework still to be decided)

| | **FNA + studio-game-foundation (C#)** | **Godot 4** |
|---|---|---|
| Deterministic simulation | `SimClock`/`Cooldown` (fixed step) and `SimRandom` (a PCG32 generator that can be saved) already exist | Possible, but the simulation must stay outside Godot's physics |
| Input | `InputActionMap` with modifier chords and double-press already exists. It would need hold durations and a release buffer | Built-in input actions; the buffer would be custom |
| Headless tests | `HeadlessLoop` + `InputScript` (scripted input keyed by frame) already exist, which fits requirement 3 well | Possible, with more setup |
| 2D rendering and VFX | `Foundation.Render2D` is still being developed in Fort Trolldor. The particle system would be built from scratch | Strong: an editor, GPU particles and animation tools |
| Content | `ContentCatalog<T>` with validation, and the `game-tools validate-json` command | Resources, or custom JSON |
| Shared with other games | Fort Trolldor and Forsaken Cyber Samurai | Earlier Godot projects |

**Current leaning:** FNA + studio-game-foundation. Most of the hard simulation and testing pieces already exist, and
spell logic in C# can be tested headless from the first day. The cost is VFX, which would have to be built from scratch. The decision
is still open. Make it with the spike below.

Whichever is chosen, keep the **simulation core engine-neutral** (plain C# or plain GDScript, with no engine
types in it). That way the framework decision only affects the presentation layer.

## Phases

0. **Archive and capture the concept.** Done: the 2018 projects are in `archive/`, and the design is in `docs/`.
1. **Spike to choose the framework** (about 2–3 days per candidate). Build the same small vertical slice in each:
   - two boxes on flat ground;
   - hold Projectile + Fire, feed mana in, release, and the projectile flies;
   - a chord window between form and element;
   - one scripted-input headless test;
   - 100 particles on screen.

   Score each against the requirements above, then pick.
2. **Simulation core** (engine-neutral):
   - input frames → `SpellIntent` (form flags, element flags, charge, direction);
   - spell objects with stats;
   - mana;
   - the clash resolver and element reactions, driven by data.

   Test it all headless.
3. **Fighter basics**: movement, jump, hitboxes and hurtboxes, the four elemental melee strikes, health and
   rounds. Decide the defence model before this phase (see [open-questions.md](open-questions.md#defence)).
4. **Talismans**: loadout and budget, stat modifiers, the versus card, the reveal of hidden slots.
5. **Presentation**: VFX for each element and form, mage art and rigs, audio (through the `audio-pipeline`
   manifest if FNA is chosen).
6. **Netcode**: local versus first. Rollback comes later and needs the deterministic core from phase 2.

## What carries over from 2018

| 2018 | 2026 |
|---|---|
| `Element` bit flags with combinations (Steam, Lava, Gas, Ice, Mud, Sand) | Kept as is: element chords and the reaction table |
| `SType` Ball/Bolt/Shield/Wall | Becomes the forms Particle/Wall/Projectile/Shield, also as bit flags so form pairs work |
| Stats: force / pierce / toughness / resist, and spell cost | Proposed stats for spell objects and clash resolution |
| Power slider | Replaced by holding to charge |
| Equipment slots: Head/Robe/Staff/Medallion | Talisman slots, both visible and hidden |
| "Peek" phase (shows one random piece of the opponent's spell) | Replaced by the versus card plus the hidden-talisman reveal |
| Turn phases, round timer, UI buttons, menus, Anima2D rigs | Dropped |
