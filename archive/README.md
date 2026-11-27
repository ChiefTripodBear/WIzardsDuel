# Archive: 2018 Unity prototypes

These are kept for reference only and are not maintained. Both are turn-based mobile designs that came before the 2026 redesign as
a real-time fighting game. See [../docs/refactor-plan.md](../docs/refactor-plan.md#what-carries-over-from-2018) for
what carries over.

| Folder | Origin | Unity | Notes |
|---|---|---|---|
| `2018-v1-prototype/` | This repo, June–August 2018 | 2018.1.5f1 | Visual prototype, menu system (LevelManagement), the `cast1 → peek → cast2 → result` phase loop, `PlayerManager` with Head/Robe/Staff/Medallion slots, the `SpellObject` ScriptableObject. Bolt was removed and must be reimported to open the graphs |
| `2018-v2-turn-based/unity-project/` | The former `WizardDuel2` repo, November–December 2018, merged here with its full history | 2018.3.0f2 | `SpellCalculator`, `Element`/`SType` bit flags (`Assets/Scripts/ScriptableObject/`), power slider, element/type buttons, red and blue wizard rigs in Anima2D, element UI SVGs |

To browse v2's original commits: `git log -- archive/2018-v2-turn-based`.
