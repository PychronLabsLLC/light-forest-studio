# Charge and shoot effect

Status: approved by Jake 2026-12-01. Size: small.

- **Why:** a beam of light charges up on a rod, shoots up, and comes down another rod; the landing rod then charges.
- **Approaches:** a branch in `engine.js` (chosen: every color choice works); a separate file would repeat the color logic.
- **Phases:** charge (default 1.8 s: glow climbs to a third of the rod, pulses under 3 per second, sparks slide down nearby rods), hold 0.2 s (tight bright
  core), shoot 0.35 s (bright head, fading tail, burst at the top), fly 0.3-0.8 s by distance (faint glints on tips along the path), land 0.4 s (streak
  down, splash, ring to nearby rods).
- **Options:** `bmn` beams at once 1-6, default 2, never sharing a rod (fewer if there are too few rods); `bmj` near or far, default far; `bmc` charge
  time 0.5-4 s, default 1.8. Speed, Light size, Brightness and Color as usual. With different rod colors, the beam keeps its starting rod's color until it lands.
- **Must hold:** pure function of time, in any order; the 16 older effects keep their frames byte for byte; preview, export and Live identical.
