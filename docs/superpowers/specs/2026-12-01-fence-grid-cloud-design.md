# Fence grid, placement sheet, cloud chamber

Status: approved by Jake 2026-12-01.

- **Fence grid** (`layout.type: 'fence'`, `layout.pitch` 4-7 ft, default 5): rows parallel to the fence, poles every pitch along it. Offsets are in half feet;
  the first one whose pole count is closest to the wanted rods is used. At 5 ft and 40 rods: the table Jake approved (rows 4 to 44 ft from the fence, first pole
  5.5 ft from the fence's right end seen from the street). Numbered row by row from the fence. Same margins as other layouts. The percent spacing does not apply.
- **Placement sheet:** printable HTML, for any layout: map, each pole's distance along and from the fence and from both fence ends, row table and diagonal checks for
  the fence grid. Written with every export and from File > Placement Sheet.
- **Cloud chamber (`cloud`):** particles cross the yard in about 0.3 s and leave thin streaks that hang, drift up, break into beads and fade. Straight, curled and forked
  tracks. Options: half-life 1-60 s (replaces time between particles, Jake 2026-12-01: each segment starts with a fresh sample (4 per second
  of half-life, 6 to 40); each particle decays at a random time, so the rate halves every half-life; a new sample joins every 4 half-lives while the old one's
  last particles still decay), streak life 1-10 s, thickness, drift, share of curls and forks, afterglow. Slanted tracks favored.
- **Must hold:** pure functions of time, older effects byte for byte, flash limits at Speed 1-3, under 10 ms per frame at 200 rods, preview, export and Live identical.
