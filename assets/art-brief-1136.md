# Art Brief Handoff for #1136 & Affected Audio/Art Review (#1148)

Status: **draft** handoff brief (#1148 -> #1136). **No art or audio has been rendered or approved.** Every new or changed item stays `draft` or placeholder until Bob reviews and approves.

---

## 1. Art Brief Handoff for #1136: `bd.egans-end` (DEC-990)

**Preserve the quiet, unoccupied Watching painting.** This view is shared across all three reserve moods of the TV backdrop `bd.egans-end` (**Watching**, **Hungry**, **Furious**).

### Base painting: **Watching** (single draft candidate for #1136)
- **Format:** Full-bleed 16:9 oil painting for a 1920 × 1080 TV.
- **Camera & composition:** Stand at a traveller's eye height on an empty muddy road entering Greyford at dusk. Two deep wheel ruts curve from the lower left toward a stone well just right of centre.
- **Story prop (DEC-985, DEC-990):** On a nearer fence post beside the road hangs a single limp grain sack, its coarse pale cloth stamped with a **simple dark millstone symbol** (Greyford's village mill mark).
- **Distant anchor:** Beyond the well, a gap in the thatched roofs frames the tiny **unlit** keep high on the distant hill. A few cottage windows glow. **Nobody has come out.**
- **Style & palette:** Weight of a 1970s dark fantasy book plate. Rough brush edges, black silhouettes, weathered umber and straw, a narrow strip of sickly amber sky beneath heavy clouds.
- **Shadow (Watching):** A long angular shadow crosses the far fields and stops at the village edge. Its source stays outside the frame.
- **TV safe zone & hard exclusions:** Keep the sack's millstone mark, well, and keep above the lower third and clear of the edges. **No** lettering, border, interface, visible Tower, heraldic crest, people, or fire in the keep.

### Shadow studies after Watching review (do not generate before Bob's "Use as draft" on Watching)
Use the selected Watching painting as the exact source for both studies. Preserve the crop, ruts, sack, roofs, windows, and skyline. Change **only** the shadow and the light it cuts off:
- **Hungry:** The shadow reaches the well. Its stone lip is half in darkness. The hanging grain sack still catches the light.
- **Furious:** The shadow swallows the well and crosses the sack. Its edge reaches along the cart ruts toward the viewer. Keep the sack's silhouette legible.

### Visual distinction rule (DEC-985, DEC-989, DEC-990)
- **Greyford's mill mark:** Simple dark **millstone symbol** on coarse pale grain sacks. Appears on: (1) the limp sack on the fence post in `bd.egans-end`, (2) the empty sack beside Tomas in `painting.quest-herald`, and (3) the full, sealed sacks stacked beside the dead garrison in `foe.keep-garrison`.
- **The Warden's crest:** **Tower-on-a-shield** heraldic crest. Kept **off** `bd.egans-end`, **scratched to a pale scar** on raiders' shields in `painting.quest-ambush`, and revealed **intact** in The Barrow on `foe.keep-garrison` shields and `item.signet` (then worn openly in `painting.quest-last-stand` and `painting.keep-sealed-door`).
- Keep the millstone mark and the tower-on-a-shield crest unmistakably distinct at TV viewing distance.

---

## 2. Affected Art List for Review (no rendering or approvals performed)

| Asset ID | Current state | Review needed for #1148 / #1136 |
|---|---|---|
| `bd.egans-end` | 38 B placeholder | **#1136 primary:** Generate Watching candidate per DEC-990 brief above; after Bob's "Use as draft", derive Hungry and Furious shadow studies. |
| `painting.quest-herald` | Rendered `.webp` | **DEC-985 review:** Add one empty coarse pale grain sack with Greyford's dark millstone mark beside Tomas at the well (optional if Bob approves a pass; text still works if visual is missed). |
| `foe.keep-garrison` | Rendered `.webp` | **DEC-985/986/989 review:** Add Greyford's full winter grain sacks (matching dark millstone mark + unbroken seals) stacked beside the rising rusted-mail garrison with intact tower-on-a-shield shields. |
| `painting.finale-win` | Rendered `.webp` | **DEC-988 review:** Currently shows only Tower top, fallen armour, and dim shard (shared by both win endings). Review with Bob whether to keep shared or add a closing beat/plate showing Greyford's restless dead stirring when the shard shatters. |
| `painting.quest-ambush` | Rendered `.webp` | **Verify only (DEC-984):** Confirm raiders' shield scars remain readable with no intact crest. |
| `item.signet` | Rendered `.webp` | **Verify only (DEC-984, DEC-989):** Confirm intact tower-on-a-shield crest visually matches `foe.keep-garrison` shields. |

---

## 3. Affected Audio List for Review (no rendering or approvals performed)

### Preserved `final` / approved audio (untouched)
All 24 existing `.m4a` voice assets in `pack.json` and their captions are preserved verbatim.

### Flagged conflict on approved audio
- **`finale-win.shattered~vo-01` (SCR-018):** Approved line (`"The shard shatters. The Tower's call goes quiet, and the roads are yours."`) does not mention Greyford's restless dead waking (DEC-988). Preserved verbatim; flagged for Bob to choose between adding a draft closing beat/illustration after it or approving a re-record (see `quests/tower-end.md`).

### New draft lines awaiting Bob's text approval (no TTS rendered)
- **TV pre-vote narration (`pack.json` `chapters[2].end`, lines 2–4):** 3 new draft lines explaining the original oath, the shard's hold over Greyford's dead, and both ending costs (106 cp, 98 cp, 104 cp). Line 1 (`last-choice.line~vo-01`) is preserved verbatim.
- **Quest scene draft lines (for engine/pack wiring after Bob's review):**
  - `quests/herald.md`: 2 draft lines (winter grain stakes, 114 cp & 103 cp).
  - `quests/ambush.md`: 4 draft lines (shared Opening 3 cart ruts/spilled grain, battle add-on, toll add-on, short-toll add-on; 94, 85, 111, 113 cp).
  - `quests/barrow.md`: 5 draft lines (sealed grain + dead garrison, unbroken seals + starve demand, Tower allegiance, garrison summoning rule, Signet pickup; 109, 110, 105, 114, 94 cp).
  - `quests/shrine.md`: 2 draft lines (optional deeper oath & shard history; 114, 114 cp).
