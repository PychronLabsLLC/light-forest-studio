# Rod spacing, flying shape, tornado, lightning, meteors

Status: approved by Jake 2026-12-01.

- **Spacing:** Settings, 60-130%, default 100%, pull toward street or center (default center). Moves the rods, so effects, preview, rod map, xLights layout and
  Live follow. Every rod stays in the yard: if the wanted spacing would push one out, the nearest possible spacing is used and shown. 100% changes nothing.
- **Flying shape (`fly`):** a shape starts at the fence, flies at a viewer on the street, grows, bursts past. Shapes ball, ring, cube, pyramid, star, random.
  View: aimed at the Street, eye level spot (default), or true 3D. Size, flight time, count 1-3, spin, path straight or swerving.
- **Tornado (`tornado`):** twisting funnel wandering the yard, with debris. Size, spin.
- **Lightning (`bolt`):** bolts drop down a rod with forks on neighbors, glow and afterimage. At most 2 strikes per second. Interval, forks, glow.
- **Meteors (`meteor`):** streaks cross at an angle and end in small ground hits. Interval, tail.
- **Approach:** branches in `engine.js` so every color choice works; shape math in `src/shared/shapes.js`. Older effects keep their frames byte for byte.
- **Must hold:** pure functions of time in any order; large yard-wide flashes at most 3 per second at any setting; bad options fall back; readable brightness; preview,
  export and Live identical; under 10 ms per frame at 200 rods.
