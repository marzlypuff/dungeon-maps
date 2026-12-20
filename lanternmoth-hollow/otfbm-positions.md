# The Lanternmoth Hollow (Tier 1): OTFBM positions

The grid is 20x15 (columns A to T, rows 1 to 15). Large and bigger tokens anchor at their top-left square (L = 2x2, H = 3x3, G = 4x4; M and smaller are 1x1). The 4x4 start square is given by its top-left corner, so I12 covers I12 to L15.

Every final map is a 1200x900 px JPG with no grid in the art.

Rules (owner): every monster starts at least 15 ft (3 empty squares, counting a token's full footprint) from every square of the green start square. Start squares use `!map -under square,20,g,i12 -t DM`. Every coordinate below was checked by `tools/check_spacing.py`: all gaps are 3 or more, no tokens overlap, and all tokens are inside the grid.

Map setup, one message at a time: `!map clear`, `!map -mapsize 20x15`, `!map -options c60`, then `!map -bg <raw URL>`.

Sizes to confirm with `!monster` in the private channel before placing: Myconid Sovereign L, Myconid Adult M, Darkmantle S, Sprite T, Giant Fire Beetle S, Pixie Wonderbringer T, Blink Dog M.

## Room 1: The Mossglow Entrance
File: `room1-mossglow-entrance.jpg`

- Start square: **I12** (I12 to L15): `!map -under square,20,g,i12 -t DM`
- 1Myconid Sovereign (L): **E4** (E4 to F5), on the northwest Spore Bed
- 2Myconid Sovereign (L): **N4** (N4 to O5), on the northeast Spore Bed
- 1Myconid Adult (M): **C7**
- 2Myconid Adult (M): **Q7**
- 3Myconid Adult (M): **F6**, south edge of the northwest Spore Bed
- 4Myconid Adult (M): **O6**, south edge of the northeast Spore Bed
- Spore Beds: **C4 to F6**, **O4 to R6**, **C9 to D11**, **Q9 to R11**
- Glowcap Cluster: **J6**

`!map -t "1Myconid Sovereign|E4|L" -t "2Myconid Sovereign|N4|L" -t "1Myconid Adult|C7|M" -t "2Myconid Adult|Q7|M" -t "3Myconid Adult|F6|M" -t "4Myconid Adult|O6|M"`

## Room 2: The Mothlight Passage
File: `room2-mothlight-passage.jpg`

- Start square: **I12** (I12 to L15): `!map -under square,20,g,i12 -t DM`
- 1Darkmantle (S): **C3** (moved off the cracked stalactite at E3; the write-up suggested D3)
- 2Darkmantle (S): **F2**
- 3Darkmantle (S): **I2**
- 4Darkmantle (S): **L2**
- 5Darkmantle (S): **N3** (moved off the cracked stalactite at P3; the write-up suggested O3)
- 6Darkmantle (S): **R4**
- 7Darkmantle (S): **C6**
- 8Darkmantle (S): **R7**
- 1Sprite (T): **E5**
- 2Sprite (T): **J4**
- 3Sprite (T): **P5**
- Giant Fire Beetle (S): **J7**
- Moth Curtain: **F5 to O8**
- Cracked Stalactites: **E3**, **P3**

`!map -t "1Darkmantle|C3|S" -t "2Darkmantle|F2|S" -t "3Darkmantle|I2|S" -t "4Darkmantle|L2|S" -t "5Darkmantle|N3|S" -t "6Darkmantle|R4|S" -t "7Darkmantle|C6|S" -t "8Darkmantle|R7|S" -t "1Sprite|E5|T" -t "2Sprite|J4|T" -t "3Sprite|P5|T" -t "Giant Fire Beetle|J7|S"`

## Puzzle Room: The Shifting Lights
File: `puzzle-shifting-lights.jpg`

No combat tokens. Start square still I12 if the map is shown: `!map -under square,20,g,i12 -t DM`

- Spiral bowl: about **G8**
- Wing bowl: about **O8**
- Leaf bowl: about **J10**

## Room 3 (Boss): The Lanternmoth Heart
File: `room3-lanternmoth-heart.jpg`

- Start square: **I12** (I12 to L15): `!map -under square,20,g,i12 -t DM`
- Wonderbringer (T): **J4**, in the moth cloud
- 1Blink Dog (M): **F5**
- 2Blink Dog (M): **O5**
- Glow Cocoons: **D4**, **Q4**, **J2**
- Dome columns: **G6**, **N6**

`!map -t "Wonderbringer|J4|T" -t "1Blink Dog|F5|M" -t "2Blink Dog|O5|M"`
