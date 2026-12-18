# Route Walk Verification Matrix (#1148)

All 8 combinations of opening order × Ambush resolution × Shrine visit walked against DEC-984..DEC-989.

| # | Opening order | Ambush choice | Shrine | Winter grain + mill mark? | Scratched -> intact crest? | Warden's demand (sealed grain -> kneel)? | Signet before Lock? | Garrison vs. village dead clear? | Both ending costs on TV before vote? |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Herald -> Ambush | Fight | Yes | Yes (Herald well sack + Ambush ruts + Barrow full sacks) | Yes (Ambush scars -> Barrow intact shields + Signet) | Yes (Barrow sealed sacks + demand) | Yes (Barrow) | Yes (Barrow + Shrine) | Yes (`chapters[2].end` + Shrine) |
| 2 | Herald -> Ambush | Fight | **No** | Yes (Herald + Ambush + Barrow) | Yes (Ambush -> Barrow) | Yes (Barrow) | Yes (Barrow) | Yes (Barrow + `chapters[2].end`) | Yes (`chapters[2].end`) |
| 3 | Herald -> Ambush | Pay toll (or short) | Yes | Yes (Herald + Ambush ruts & toll line + Barrow) | Yes (Ambush Opening 2 + toll line -> Barrow) | Yes (Ambush hint + Barrow explicit) | Yes (Barrow) | Yes (Barrow + Shrine) | Yes (`chapters[2].end` + Shrine) |
| 4 | Herald -> Ambush | Pay toll (or short) | **No** | Yes (Herald + Ambush + Barrow) | Yes (Ambush -> Barrow) | Yes (Ambush + Barrow) | Yes (Barrow) | Yes (Barrow + `chapters[2].end`) | Yes (`chapters[2].end`) |
| 5 | Ambush -> Herald | Fight | Yes | Yes (Ambush ruts + Herald well sack + Barrow) | Yes (Ambush -> Barrow) | Yes (Barrow) | Yes (Barrow) | Yes (Barrow + Shrine) | Yes (`chapters[2].end` + Shrine) |
| 6 | Ambush -> Herald | Fight | **No** | Yes (Ambush + Herald + Barrow) | Yes (Ambush -> Barrow) | Yes (Barrow) | Yes (Barrow) | Yes (Barrow + `chapters[2].end`) | Yes (`chapters[2].end`) |
| 7 | Ambush -> Herald | Pay toll (or short) | Yes | Yes (Ambush ruts & toll line + Herald + Barrow) | Yes (Ambush -> Barrow) | Yes (Ambush + Barrow) | Yes (Barrow) | Yes (Barrow + Shrine) | Yes (`chapters[2].end` + Shrine) |
| 8 | Ambush -> Herald | Pay toll (or short) | **No** | Yes (Ambush + Herald + Barrow) | Yes (Ambush -> Barrow) | Yes (Ambush + Barrow) | Yes (Barrow) | Yes (Barrow + `chapters[2].end`) | Yes (`chapters[2].end`) |

## Edge-case checks
- **Player misses the visual sack clue at the well (DEC-985):** Spoken/captioned lines in The Herald ("Winter grain... empty mill-marked sack") and The Barrow ("Sacks of Greyford's winter grain... every millstone mark intact. Not a single sack has been opened.") carry the full reveal in words alone.
- **No extra fight or v1.1 recap:** Both endings resolve directly after the `tower-end` iPad vote.
- **Warden's allegiance hidden until The Barrow (DEC-984):** Neither `intro.lines` (#1115), `chapters[0].start`, `herald`, nor `ambush` (fight or toll) names the Warden or shows his intact crest.
