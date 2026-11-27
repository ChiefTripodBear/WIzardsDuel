# Design

Status of each item:

- **Decided**: agreed. Change it only on purpose, and record why.
- **Proposed**: a suggestion that hasn't been agreed yet.
- **Open**: see [open-questions.md](open-questions.md).

## Pitch

A 2D side-on versus fighting game in the tradition of Street Fighter and Mortal Kombat, between two mages.
There's no light, medium or heavy attack ladder and no memorised motion inputs. You build every spell as you
cast it from a small grammar, and you pay for it from a mana bar. Each mage's **talismans**
strengthen some kinds of magic and weaken others. Before the round, you can see some of your
opponent's talismans but not all of them.

The fight is about reading the opponent. A big spell takes time to charge, and its shape and element are visible
while it charges, so it can be punished. When two spells meet, they react according to fixed rules.

## Spell grammar (decided)

```
spell = form(s) + element(s) + charge + direction
```

Players learn about 8 inputs, and the depth comes from how they combine.

### Controller layout (decided, button assignment provisional)

| Input | Role |
|---|---|
| Left stick | Movement. It is also read when a spell is released, to set the spell's direction |
| Right stick | **Not used**, on purpose. The right thumb stays on the face buttons for element chords |
| LB / RB / LT / RT | The four **forms**: Particle, Wall, Projectile, Shield (which button is which is still provisional and should be rebindable) |
| X / Y / A / B | The four **elements**: Earth, Air, Fire, Water (in the order first written down; provisional) |

### Charge: one meter (decided)

- **Form buttons choose the shape.** You hold them like a stance. Holding a form does not charge anything.
- **Holding an element button feeds mana** into the spell. The longer you hold, the more mana goes in and
  the bigger the effect.
- **Releasing the element button casts the spell.**
- **A tap is a fast cast with the minimum amount of mana.** This is the quick poke.
- **If you're hit while charging, the mana fed in so far is lost.** This makes it risky to commit to a
  big charge.
- **Chord window:** buttons pressed within a few frames of each other count as pressed together (value to be
  tuned; a starting guess is 3–5 frames at 60 Hz). This applies to form + form, element + element, and
  form + element.

### Direction: read from the stick at release (decided)

- There is no direction-modifier button. When the spell is released, the left stick's direction sets
  where it goes.
- With the stick neutral, the spell goes toward the opponent. Up, down and back change it. Each
  form interprets the direction in its own way: Particle + up could be a launch upward, and Wall + down could be a
  wall raised from the ground.
- This frees the fourth shoulder button for the Shield form.
- There is a known conflict with holding back to walk or block. See [open-questions.md](open-questions.md#defence).

## Forms

| Form | On its own | Status |
|---|---|---|
| **Particle** | Loose particles. Used alone, it mostly gives **movement**: a dash, a float or a rocket jump, depending on the direction | Decided |
| **Wall** | A barrier that is placed or raised | Decided |
| **Projectile** | Something that travels | Decided |
| **Shield** | A defensive ward around the caster. The element changes what it does: fire burns attackers, air deflects, earth soaks damage, water cleanses or heals | Decided (form); element behaviour proposed |

Form pairs, from holding two shoulder buttons:

| Pair | Result | Status |
|---|---|---|
| Particle + Wall | A wave of small particles. With fire it becomes a **rain of fire** | Decided |
| Particle + Projectile | A cluster of shards or arrows | Decided |
| Shield + Projectile | Reflect | Proposed |
| Wall + Projectile | A moving wall or battering ram | Proposed |
| Shield + Particle | Motes orbiting the caster, or a burst when struck | Proposed |
| Shield + Wall | Open | Open |

## Elements

### Base and combined elements (decided)

Holding two face buttons together makes a combined element. The right stick isn't used, so the thumb
can press two buttons at once. The combinations come from the 2018 v2 prototype:

| | Fire | Air | Earth | Water |
|---|---|---|---|---|
| **Fire** | Fire | Gas | Lava | Steam |
| **Air** | | Air | Sand | Ice |
| **Earth** | | | Earth | Mud |
| **Water** | | | | Water |

(Air + Water = Ice came from the 2018 code and could be reconsidered.)

### Element properties (decided approach, values proposed)

Elements set **properties**. They don't have hand-made spells. Forms set the **shape and behaviour**.

| Element | Main property |
|---|---|
| Fire | Damage over time and burning; consumes air |
| Earth | Mass, knockback and durability; good at blocking |
| Water | Pushing, slowing and putting fires out |
| Air | Speed, lift and mobility |

A combined element takes properties from both parents and adds its own (for example, Steam blocks sight
and Mud slows movement).

## Elemental melee (decided)

Pressing an element button **without a form** does a close-range elemental strike, which serves as the
"martial" side of a mage. Between them, the four strikes cover the four basic fighting-game jobs:

| Element | Melee strike | Job |
|---|---|---|
| Air | An upward strike that launches the opponent | **Launcher / juggle** |
| Fire | A blast at mid height that knocks the opponent back | **Making space** |
| Earth | A low sweep | **Low attack** |
| Water | An anti-air, for example an axe kick | **Anti-air** |

Still open: how much melee costs in mana, and what a combined element does in melee (for example Fire + Water with no form).

## Systemic effects and clashes (decided)

Spells are simulated objects with properties. They are not a hand-written table of spells. When two spells
meet, a single set of rules decides what happens, so the developer doesn't write each outcome.

- **Every spell has** its element(s), its form, the mana invested, and stats. The proposed stats are
  force, pierce, toughness and resistance, carried over from the 2018 v2 prototype.
- **Clashes are resolved from those properties.** For example, the invested mana adjusted by the
  attacker's pierce and the defender's resistance decides which spell survives and how much of it is left.
- **Elements react.** The combined-element table above doubles as the reaction table. A water projectile
  hitting a fire wall makes **steam**: a cloud that blocks sight. Fire meeting earth leaves **lava** on the
  ground. Air feeding fire makes the fire bigger.
- **Reactions can leave things behind.** Clouds, puddles, burning ground and debris are new objects on the
  stage, and those objects have properties of their own.
- Outcomes are data plus rules, never a hard-coded case per pair. A new form or element should work with all
  the existing ones without extra work.

## Talismans and loadout (decided)

- Each mage wears talismans that **augment forms or elements**. Every talisman is a **trade-off**, for
  example "Water up, Fire down". None is a straight upgrade.
- A **loadout budget** stops players stacking everything.
- **Versus card:** before the round, a large card shows the talismans worn in visible slots, so each
  player knows roughly what the other has invested in.
- **Hidden slots** (on the back or at the waist) don't appear on the card.
- **Reveal:** the first time a hidden talisman triggers, it flashes on the character and is added to the
  opponent's card. You find out by fighting.
- Possible things a talisman could change (proposed): element strength, form strength, how fast mana feeds in,
  mana efficiency, the maximum charge, and mana regeneration.

Related earlier work: v1 had equipment slots for Head, Robe, Staff and Medallion, and v2 had a "peek" phase
that showed one random piece of the opponent's spell. The versus card and the hidden reveal take the place of both.

## Match structure

- Best-of rounds, in the usual fighting-game format (decided in principle; how many rounds is still to be decided).
- Meters: **health** and **mana** (decided), plus **martial** and **magic** combo bars (the idea is decided;
  how they work is open).
