# Open questions

## Defence

There are three options, and none has been picked yet:

1. **Hold back to block**, as in Street Fighter. This conflicts with reading the stick at release:
   holding back while charging could mean "block" or "cast backwards".
2. **The Shield form only.** Defending then costs mana and is a deliberate choice.
3. **Both.** For example, holding back is a free physical guard against melee but not against spells, and Shield
   is a magic guard that costs mana. This is the current leaning, but it hasn't been decided.

Whichever is chosen also has to answer two follow-up questions: does the stick direction at release ignore
"back" while you're blocking, and can you chip damage through a Shield?

## Spell grammar

- Which shoulder button is which form, and which face button is which element.
- The length of the chord window, in frames.
- What each direction does for each form (up, down and back for Particle, Wall, Projectile and Shield).
- Shield + Wall: what does it do?
- Should Air + Water make Ice, or something else?
- Can a form be added or changed while the element is still charging, or is the form fixed when charging
  starts?

## Mana

- How mana regenerates: passively, only when not casting, by meditating, or from landing hits.
- Whether elemental melee costs mana.
- Overcharge: what happens if you keep feeding mana past the cap (backfire, a cap with nothing extra, or a
  self-damage risk).

## Combo bars

- What the **martial** bar and the **magic** bar are for, and how each fills and is spent (for example,
  whether martial fills from melee hits, and whether magic fills from clashes you win).

## Combined-element melee

- What pressing two face buttons does with no form held.

## Scope

- Local versus first; online with rollback netcode later? The sim should be designed to be deterministic
  from the start either way. See [refactor-plan.md](refactor-plan.md).
- Do mages have identities of their own (base stats or a signature form), or are they defined only
  by their talismans?
- Stages: plain flat ground, or stage hazards that interact with elements (water on the ground,
  flammable grass)?
