# Wizards Duel

A 2D versus fighting game where two mages duel. There are no light, medium or heavy attacks. You build
each spell as you cast it from a **form** (shoulder buttons), an **element** (face buttons), a
**charge** (how long you hold) and a **direction** (the left stick). Spells use mana, talismans
strengthen some kinds of magic at the cost of others, and spells that meet in the air react with each
other according to fixed rules.

> **Status: parked (November 2026).** This is a concept capture, not a working build. The 2018 Unity
> prototypes are archived, and the next build will use a new framework (not chosen yet).

## Where things are

| Path | What it is |
|---|---|
| [docs/design.md](docs/design.md) | The current design: controls, spell grammar, the systemic clash model, talismans, and the decisions made so far |
| [docs/open-questions.md](docs/open-questions.md) | What is still undecided |
| [docs/refactor-plan.md](docs/refactor-plan.md) | How to move off Unity: framework candidates and how to pick one, phased build plan, what carries over |
| [archive/](archive/README.md) | The two 2018 Unity prototypes (turn-based, mobile), kept for reference with their full git history |

## History

- **2018, v1 prototype** (this repo): a Unity 2018.1 turn-based mobile prototype with a
  `cast → peek → cast → result` turn loop and four equipment slots.
- **2018, v2 turn-based** (formerly the `WizardDuel2` repo, merged here with its history): Unity 2018.3, with
  element combinations as bit flags, spell types (Ball/Bolt/Shield/Wall), a power slider and stat-based
  resolution.
- **2026, redesign**: changed to a real-time 2D fighting game. See [docs/design.md](docs/design.md).
