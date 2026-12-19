# Skyglass Roost (Tier 2): OTFBM positions

The grid is 20×15 (columns A–T, rows 1–15). Large and bigger tokens anchor at their top-left square (L = 2×2, H = 3×3, G = 4×4; M and smaller are 1×1). The 4×4 start square is given by its top-left corner, so I12 covers I12:L15.

Every final map is a 1200×900 px JPG with no grid in the art.

**Rules (owner):** every monster starts at least 15 ft (3 empty squares, counting a token's full footprint) from every square of the green start square. Start squares use `!map -under square,20,g,i12 -t DM`. Every coordinate below was checked by `tools/check_spacing.py`: all gaps are 3 or more, no tokens overlap, and all tokens are inside the grid.

Map setup, one message at a time: `!map clear`, `!map -mapsize 20x15`, `!map -options c60`, then `!map -bg <raw URL>`.

## Room 1: The Outer Landing
File: `room1-outer-landing.jpg`

- Start square: **I12** (I12:L15): `!map -under square,20,g,i12 -t DM`
- Wyvern (L): **J2** (J2:K3)
- 1Manticore (L): **E2** (E2:F3)
- 2Manticore (L): **O2** (O2:P3)
- 3Manticore (L): **G6** (G6:H7)
- 4Manticore (L): **M6** (M6:N7)
- 5Manticore (L): **D11** (D11:E12)
- Glare Patches: **E4:F5**, **N3:O4**, **P9:Q10**
- Nest Wind-Chimes: **D8**, **R6**

`!map -t "Wyvern|J2|L" -t "1Manticore|E2|L" -t "2Manticore|O2|L" -t "3Manticore|G6|L" -t "4Manticore|M6|L" -t "5Manticore|D11|L"`

## Room 2: The Swaying Span
File: `room2-swaying-span.jpg`

- Start square: **I12** (I12:L15): `!map -under square,20,g,i12 -t DM`
- Young Red Dragon (L): **H2** (H2:I3)
- Oni (L): **L2** (L2:M3)
- Bridge: **H6:M9**
- Bridge Anchor Ropes: **H6**, **M6**

`!map -t "Young Red Dragon|H2|L" -t "Oni|L2|L"`

## Room 3: The Shard Gallery
File: `room3-shard-gallery.jpg`

- Start square: **I12** (I12:L15): `!map -under square,20,g,i12 -t DM`
- 1Gargoyle (M): **H2**
- 2Gargoyle (M): **M2**
- 3Gargoyle (M): **F7**
- 4Gargoyle (M): **O7**
- 5Gargoyle (M): **D8**
- 6Gargoyle (M): **Q8**
- 1Will-o'-Wisp (T): **J5**
- 2Will-o'-Wisp (T): **K5**
- 3Will-o'-Wisp (T): **G8**
- 4Will-o'-Wisp (T): **N8**
- 5Will-o'-Wisp (T): **J4**
- Shard Crust: **C3:F5**, **O3:R5**, **C10:E12**, **P10:R12**
- Heart Growth: **J8:K9**

`!map -t "1Gargoyle|H2|M" -t "2Gargoyle|M2|M" -t "3Gargoyle|F7|M" -t "4Gargoyle|O7|M" -t "5Gargoyle|D8|M" -t "6Gargoyle|Q8|M" -t "1Will-o'-Wisp|J5|T" -t "2Will-o'-Wisp|K5|T" -t "3Will-o'-Wisp|G8|T" -t "4Will-o'-Wisp|N8|T" -t "5Will-o'-Wisp|J4|T"`

## Room 4: The Roc's Nest
File: `room4-rocs-nest.jpg`

- Start square: **I12** (I12:L15): `!map -under square,20,g,i12 -t DM`
- Roc (G): **I3** (I3:L6)
- Young Green Dragon (L): **D7** (D7:E8)
- Nest Branches: **G3:N7**
- Hanging Branch Snares: **E5**, **P5**

`!map -t "Roc|I3|G" -t "Young Green Dragon|D7|L"`

## Puzzle Room: The Prism Walk
File: `puzzle-prism-walk.jpg`

No combat tokens. Start square still I12 if the map is shown: `!map -under square,20,g,i12 -t DM`

## Room 5 (Boss): The Skyglass Crown
File: `room5-skyglass-crown.jpg`

- Start square: **I12** (I12:L15): `!map -under square,20,g,i12 -t DM`
- Ki-rin (H): **I6** (I6:K8), hovering over the open center
- 1Peryton (M): **G2**
- 2Peryton (M): **N2**
- 3Peryton (M): **C7**
- 4Peryton (M): **R7**
- 5Peryton (M): **E12**
- Crown Shards: **D4**, **Q4**, **D11**, **Q11**

`!map -t "Ki-rin|I6|H" -t "1Peryton|G2|M" -t "2Peryton|N2|M" -t "3Peryton|C7|M" -t "4Peryton|R7|M" -t "5Peryton|E12|M"`
