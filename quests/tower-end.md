# The Warden & Final Choice (`tower-end`, SCR-018)

Status: **draft** TV pre-vote narration added in `pack.json` (`chapters[2].end`); all approved/final voice lines preserved verbatim. **One approved-line conflict flagged below (SCR-018 vs DEC-988).**
No extra fight after the Warden falls. No v1.1 recap.

## Preserved final boss lines (do not alter)

| Asset / Slot | Status | Text | Code points |
|---|---|---|---|
| `boss.opening~vo-01` | **final** (2026-12-10) | `The Warden waits at the top, in what is left of his armour. "I kept it forty years," he says. "Then it spoke."` | 110 |
| `board.phase~vo-01` | **final** (2026-12-10) | `The Warden changes.` | 19 |
| `board.falls~vo-01` | **final** (2026-12-10) | `The Warden falls.` | 17 |

## TV narration BEFORE the iPad vote (`pack.json` `chapters[2].end`)

Plays on the required route even when the party skipped The Shrine (DEC-987, DEC-988, DEC-989).

| Line | Status | Text | Code points |
|---|---|---|---|
| Line 1 (`last-choice.line~vo-01`) | **final** (preserved verbatim) | `The Warden falls. Beneath the keep lies the shard he swore to guard.` | 68 |
| Line 2 (original oath + shard role) | **draft** (in `pack.json`) | `He once swore to guard Greyford from the Tower. His shard holds the village's dead asleep in their graves.` | 106 |
| Line 3 (shatter cost — DEC-988) | **draft** (in `pack.json`) | `Shatter the shard, and the Tower's call ends, but Greyford's restless dead will wake in the earth.` | 98 |
| Line 4 (oath cost — DEC-987, DEC-988) | **draft** (in `pack.json`) | `Renew his first oath to guard Greyford, and the dead stay still, but the Tower will call to you in turn.` | 104 |

### Pre-vote clarity check (without The Shrine)
- **Whom would the heroes serve by taking the oath?** Greyford ("Renew his first oath to guard Greyford"), NOT the Tower.
- **What does Greyford risk if the shard is shattered?** "Greyford's restless dead will wake in the earth."
- **What do the heroes personally risk if they renew the oath?** "the Tower will call to you in turn."
- **Why did the garrison rise while the shard was intact, and whose graves would stir?** Covered on the required route by The Barrow ("Only those bound by his crest rise at his call; the rest of the dead still sleep") + Line 2 ("His shard holds the village's dead asleep in their graves").

## iPad vote options (`pack.json` `scenes[5]` `tower-end`)
- `break-the-seal`: `Shatter the shard` (preserved; ends the call, wakes Greyford's restless dead).
- `swear-the-oath`: `Swear the oath` (preserved; renews his first oath to guard Greyford, keeps the dead asleep, exposes the new guardians to the Tower's call).
- Tie lines preserved verbatim (**final**): `tie.line~vo-01` (`A tie. Vote once more.`, 22 cp), `finale-tie.again~vo-01` (`Tied again. The draw decides.`, 29 cp).

## Preserved ending lines & FLAGGED CONFLICT (SCR-018 vs DEC-988)

| Ending / Asset | Status | Text | Code points |
|---|---|---|---|
| `win-break` / `finale-win.shattered~vo-01` | **approved/final** (preserved verbatim) | `The shard shatters. The Tower's call goes quiet, and the roads are yours.` | 73 |
| `win-oath` / `finale-win.oath~vo-01` | **approved/final** (preserved verbatim) | `You swear his oath and take up his watch. The Tower called to him once. It will call to you.` | 92 |
| `loss: corruption` | **approved/final** (preserved verbatim) | `One of you hears the Tower call, and goes to it. Without them, the hunt is over.` | 80 |
| `loss: skulls` | **approved/final** (preserved verbatim) | `The last skull falls. The Tower's shadow covers the land, and the roads are his for good.` | 89 |
| `loss: buildings` | **approved/final** (preserved verbatim) | `Four strongholds have fallen. There is nowhere left to hold, and his raiders own the land.` | 90 |

### FLAGGED CONFLICT: SCR-018 (`finale-win.shattered~vo-01`) vs DEC-988
- **Conflict:** Approved SCR-018 shattering narration (`finale-win.shattered~vo-01.caption` and `pack.json` `endings.win[0].text`) ends with `"The shard shatters. The Tower's call goes quiet, and the roads are yours."` It does not mention Greyford's restless dead waking after the shard breaks (DEC-988).
- **Action taken:** Preserved verbatim per standing rule (never overwrite approved lines).
- **Proposed resolution for Bob's review (choose one):**
  1. **Keep SCR-018 audio/caption unchanged** and add a short **draft closing beat** after it (e.g. `"Down in the valley, the earth over Greyford's old graves begins to stir."` — 71 cp, draft) paired with an illustration review of `painting.finale-win` (or a shattering-specific closing plate).
  2. **Re-record SCR-018** with Bob's approval so the single shattering line carries both the freed roads and the waking dead (e.g. `"The shard shatters. The Tower's call dies, the roads are free, and Greyford's old graves begin to stir."` — 104 cp, draft).
- Neither choice adds a second battle or a v1.1 recap.
