# The Ambush (`ambush`, Muted Forest — `N-muted-forest`)

Status: **draft** story additions (#1148; DEC-984, DEC-985). Existing approved/final lines are preserved verbatim.
Rule (DEC-984): **Keep the Warden's allegiance hidden here.** The raiders have scratched the crests off their shields and never name who hired them. Make the connection to Greyford's missing winter grain carts clear whether the heroes fight or pay the toll.

## Preserved approved / final lines (do not alter)

| Slot | Status | Text | Code points |
|---|---|---|---|
| Opening (1) | Approved (2026-11-06) | `Felled trees block the forest road. Men step out from behind them, bows drawn.` | 78 |
| Opening (2) | Approved (2026-11-06) | `Their shields have had a crest scratched off.` | 45 |
| Outcome: `fight` (`ambush.fight-won~vo-01`) | **final** (2026-12-10) | `The last raider runs. Every scratched crest on their shields was the same shape.` | 80 |
| Outcome: `pay-the-toll` | Approved (2026-11-06) | `"Ten gold, and you walk." You pay, and they melt back into the trees.` | 69 |
| Outcome: `outcomeShort` | Approved (2026-11-06) | `You don't have ten. They take what you have, and a beating for the rest.` | 72 |
| End hook | Approved (2026-11-06) | `The road is clear. Past the trees, the old keep stands on its hill.` | 67 |

## New draft lines (#1148 — DEC-984, DEC-985: grain link on BOTH battle and toll routes)

Every line is **draft** and <= 120 code points.

| Route / Slot | Status | Text | Code points |
|---|---|---|---|
| Opening (3, shared — both routes & orders) | draft | `Deep cart ruts cut the mud behind the logs. Spilled grain lies trampled beside a broken wheel.` | 94 |
| Battle add-on (after `ambush.fight-won~vo-01`) | draft | `None of them carry Greyford's grain. The carts were hauled east, toward the old keep.` | 85 |
| Toll add-on (after `pay-the-toll`) | draft | `"Greyford's grain pays our lord's tribute," the leader says, shield scar turned toward you. "Tell the village."` | 111 |
| Toll short add-on (after `outcomeShort`) | draft | `"Greyford's grain is already east," a raider calls back, shield scar flashing in the gloom. "Tell them to kneel."` | 113 |

### Why both routes work in either opening order
- **Fight route:** Heroes see spilled grain and cart ruts (Opening 3), win and see every scratched shield bore the same shape (`ambush.fight-won~vo-01`), and learn the grain carts went east toward the keep.
- **Toll route (full or short):** Heroes see spilled grain and cart ruts (Opening 3), see the scratched-off shield crest (Opening 2 + toll add-on), and hear directly that Greyford's grain was taken as tribute for an unnamed lord east of the woods.
- **Ambush-first (before Herald):** Opening 3 + battle/toll add-on establish stolen grain and scratched crests even before Tomas explains winter starvation at the well.

## Illustration cue (`painting.quest-ambush`)
- Keep existing painting composition; verify the pale scratched-off scars on the raiders' round shields stay readable with **no whole crest** visible (DEC-984).
