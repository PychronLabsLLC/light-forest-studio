# Pixel spacing 2.25 in

Status: approved by Jake 2026-12-01 (50 pixels per rod, 4.5 ft lit).

- `layout.pixelIn`: 4 (default) or 2.25. Pixel counts, wiring and channels do not change. Lowest pixel stays 3.6 in above ground; lit height 0.3-4.8 ft.
- Effects think in "design" heights (0.3-8.3 ft). Real heights are a straight scaling of them: design elevation = k x ground + design height, k = 4 / pixelIn.
  So anything level in an effect is level in the yard, waves still reach the top, and 4 in is byte for byte as before. Round 3D shapes become shorter than wide.
- The flying shape uses real positions, so it stays true from the street.
- Preview, surroundings light, xLights layout and rod setup use real heights.
