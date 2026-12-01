# Rods light their surroundings

Status: approved by Jake 2026-12-01. Size: medium. **(call)** marks Claude's proposals.

- **Why:** the LEDs should light up what is around them in the preview.
- **Goals:** lawn, ground beyond it, palm, fence and rods receive light from the LEDs, live, with correct color and distance.
- **Non-goals:** shadows, light bouncing more than once, haze, exact real-world brightness. **Anti-goals:** export or Live bytes change; LED dots
  change hue; preview drops under 60 fps at 40 rods.

## Approaches (measured on this Mac, 8.3 ms per frame at 120 fps)
- **A. Light map. Chosen by Jake.** 256x256, 1,000 lights: 1.0 ms. Room for slower computers; pools slightly soft.
- B. Every screen pixel, 200 lights: 5.5 ms. Crisper, simpler, steppier in height.
- Dropped: painted spots under rods; they ignore how high the light is.

## Design
- **Lights:** one per rod height (25 per rod), the mean of its two pixels in linear light. Above 1,000 lights (over 40 rods), neighboring heights are
  grouped so the count stays at most 1,000 **(call)**.
- **Lawn and ground:** a floating-point map (8-bit if unsupported) over the yard plus 12 ft around it, redrawn only when the frame or the slider changes. Each
  texel adds every light with inverse-square falloff and surface angle, at the lawn's true height. Nearest distance clamped to 0.5 ft.
- **Palm, fence, rods:** per vertex, up to 200 grouped lights (5 heights each), on meshes cut fine enough to show it. Fronds light on both faces. A rod also
  receives its own light.
- **Color:** light times surface color, then one hue-keeping curve so bright spots roll off instead of clipping to white **(call)**. LED dots keep
  today's drawing and their own Preview brightness curve.
- **Setting:** "Surroundings light", 0-3, step 0.1, default 1, 0 is exactly today's picture. Stored as `render.surround`; older projects get 1.
- **Moonlight** and scene colors stay as they are.

## Acceptance
- At 0, screenshots match today's byte for byte in all 4 views. Hue test passes at 0, 1 and 3.
- One lit rod: lawn brightness falls with distance from it, the pool has the LED's hue within 15 degrees, and lowering the lit height brightens and tightens the pool.
- Two rods of different colors: each side of the lawn shows its own color. Nothing lit: same picture as at 0.
- Fence, trunk and a neighboring rod get brighter when a rod next to them is lit, and only on faces turned to it.
- Any layout from 4 to 200 rods, and switching layouts, works. A lost graphics context does not break playback.
- Preview 60 fps or more with Live on (40 rods); Live still at least 39.5 fps. 200 rods at least 30 fps.
- Export and Live bytes identical to before (golden and live tests unchanged). Tests and screenshots run without taking focus.
