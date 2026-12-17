# Story Beats & #1115 Start-Flow Coordination (#1148)

Status: **draft** coordination notes (#1148). All approved/final lines in `pack.json` are preserved verbatim.

## 1. Coordination with #1115 (Start Flow — accepted 2026-12-17)

Source: `bpaksi/bloodtower` `design/game-design/specs/ruined-keep-start-flow-script.md`.
Rule: Do **not** repeat locked Chapter 1 text ("the roads are closed", "a cart a week", "Will you go?"), and keep the Warden hidden until The Barrow (DEC-984).

| Beat / Slot | Surface | Status | Text | Code points |
|---|---|---|---|---|
| `begin.title` | TV Begin panel | Accepted (#1115) | `The Ruined Keep` | 15 |
| `intro.lines` (1) | TV over `painting.cover` | Accepted (#1115) | `A storm gathers over the old keep on its hill.` | 46 |
| `intro.lines` (2) | TV over `painting.cover` | Accepted (#1115) | `Below it, Greyford has barred its doors and lit what lamps it has.` | 66 |
| `intro.lines` (3) | TV over `painting.cover` | Accepted (#1115) | `Tomas the herald waits at the well. [pause 1] He is asking for help.` | 58 (stripped) |
| `first_move.line` | TV banner, turn 1 | Accepted (#1115) | `The herald waits at the well in Egan's End, in the north. Heroes, move there.` | 77 |
| `first_move.ipad` | Acting iPad, turn 1 | Accepted (#1115) | `Your roll is on the TV. Move your figures on the Board toward Egan's End, in the north.` | 87 |
| `chapter-card.01~vo-01` | TV Chapter 1 card | Approved/final | `Hear the herald in Greyford. Then open the forest road.` | 55 |
| `chapters[0].start` | TV Chapter 1 opening | Approved (2026-11-06) | `The roads out of Greyford are closed. Raiders have taken every cart for a month, and the lord's men are not coming.` | 115 |

### Hand-off into Chapter 1 & `bd.egans-end` (DEC-990)
- On arrival at `N-egans-end` (`seq.egans-end.first`), the TV shows `bd.egans-end` (**Watching** reserve mood): quiet, unoccupied road into Greyford at dusk, empty cart ruts to the well, limp mill-marked grain sack on a nearer fence post, unlit keep on the distant hill, nobody out.
- Entering the village (`herald`, `painting.quest-herald`) brings out Tomas at the well, where he reveals what the stolen carts carried: **Greyford's winter grain** (DEC-985).
- Nothing in `intro.lines`, `chapters[0].start`, `herald`, or `ambush` names the Warden or shows his crest.

## 2. Chapter & Seal Beats (`pack.json`)

| Beat | Asset / Path | Status | Text | Code points |
|---|---|---|---|---|
| Ch 1 end | `chapters[0].end` / `chapter-win.01~vo-01` | Approved/final | `The roads are open. On the far hill, a fire burns in the old keep, where no one has lived for forty years.` | 106 |
| Seal 1 | `seal-break.01~vo-01` | Approved/final | `The roads are clear, and a seal breaks like an old oath giving way. Ahead stands the Ruined Keep.` | 97 |
| Ch 2 card | `chapter-card.02~vo-01` | Approved/final | `Go down into the barrow under the old keep. Find the shrine on the road beside it.` | 82 |
| Ch 2 start | `chapters[1].start` | Preserved | `The east road is open. The ruined keep stands close, and a fire still burns in it.` | 82 |
| Seal 2 | `seal-break.02~vo-01` | Approved/final | `The Keep gives up its dead, and a second seal cracks. The Tower waits.` | 70 |
| Ch 3 card | `chapter-card.03~vo-01` | Approved/final | `Open the sealed gate on the Tower road. Break his guard on the Grass Sea. Then climb.` | 85 |
| Ch 3 start | `chapters[2].start` | Preserved | `Every road is open. The Tower stands ahead, and the gate on its road is still sealed.` | 85 |
| Seal 3 | `seal-break.03~vo-01` | Approved/final | `The last stand holds, and the third seal breaks. Only the Warden remains.` | 73 |
| Ch 3 end (line 1) | `chapters[2].end` / `last-choice.line~vo-01` | **final** (preserved) | `The Warden falls. Beneath the keep lies the shard he swore to guard.` | 68 |
| Ch 3 end (line 2) | `chapters[2].end` | **draft** (#1148) | `He once swore to guard Greyford from the Tower. His shard holds the village's dead asleep in their graves.` | 106 |
| Ch 3 end (line 3) | `chapters[2].end` | **draft** (#1148) | `Shatter the shard, and the Tower's call ends, but Greyford's restless dead will wake in the earth.` | 98 |
| Ch 3 end (line 4) | `chapters[2].end` | **draft** (#1148) | `Renew his first oath to guard Greyford, and the dead stay still, but the Tower will call to you in turn.` | 104 |

## 3. Finale Beats & SCR-018 Conflict Flag
- `finale-win.shattered~vo-01` / `endings.win[0]` (**approved/final**, preserved verbatim): `"The shard shatters. The Tower's call goes quiet, and the roads are yours."` (73 cp)
  - **Conflict flagged (DEC-988):** Ends with the roads free and does not show Greyford's restless dead waking. See `quests/tower-end.md` and `assets/art-brief-1136.md` for Bob's review options.
- `finale-win.oath~vo-01` / `endings.win[1]` (**approved/final**, preserved verbatim): `"You swear his oath and take up his watch. The Tower called to him once. It will call to you."` (92 cp). Aligns with DEC-987 and DEC-988.
