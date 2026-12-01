# Rod setup sequence

Status: approved by Jake 2026-12-01. Size: small.

- **Why:** find wiring, order, color and power mistakes quickly while installing the rods.
- **Goal:** a "New Rod Setup Sequence" menu item loads segments that work in preview, Live and xLights export.
- **Non-goals:** controller configuration, automatic fault detection. **Anti-goal:** a test that draws dangerous power by default.
- **Approaches:** A, setup effects used as ordinary segments (chosen). B, a setup screen with Next buttons: handier at one rod, does not export.
  C, xLights-only test: misses bugs in this app's path.

## Segments
Local time (segment start = 0), scaled by segment speed. White or pure colors. No fades, no unlit glow.

| Effect | Seconds | Shows |
|---|---|---|
| `su_color` | 12 | All pixels red, green, blue, white, 3 s each |
| `su_rod` | rod count | One rod at a time, 1 s each, white |
| `su_id` | 30 | Rod number in pixels (below) |
| `su_walk` | 10 | Pixel 1 to 50 on every rod, 0.2 s each, white |
| `su_sides` | 30 | Up side green, down side blue; pixel 1 red, pixels 25 and 26 yellow, pixel 50 white |
| `su_level` | 10 | White line at one true elevation, rising from lowest to highest pixel |
| `su_dir` | 10 | Left to right (red, 5 s), then front to back (blue, 5 s), seen from the street |
| `su_ramp` | 15 | White rising to "Ramp top" over 10 s, then holding 5 s |

`su_id`, both sides alike, counting pixel heights from the bottom (1 to 25): ones are pixels 1-9 (first five green, rest yellow);
white separator at 11; tens are 12-20 (first five red, rest magenta); white separator at 22; hundreds are 23-24 (blue). Rod 7: five green, two yellow.

## Power
Every effect except the ramp is at most 30% (`0.3 * min(1, brightness)`). Ramp top is 0.1-1.0, default 0.3; only the user raises it.

## Calls by Claude
Setup effects live in `src/shared/setup.js`; `engine.js` and the 16 golden checks do not change. The new sequence keeps the current
project's layout, controller, group and frame time. The corner tag names what is lit ("Rod 12", "Pixel 7", "Red").
