# Fiber pulses and sonar sweep

Status: approved by Jake 2026-12-01.

- **Fiber (`fiber`):** packets run along links between neighboring poles (closer than 1.25 x spacing; separate groups are joined by their shortest link). Snake: up one
  pole, dark gap, down the next. Wire: along one height. They may split into dimmer ones, and when two meet, one ends with a soft flash. Options: packets 1-12 (5),
  speed, tail, chance to split, path snake/wire (snake), idle glow.
- **Sonar (`sonar`):** a curtain of light turns around a center and leaves a fading trail; poles ping as it passes; hidden targets ping brighter with a spreading ring and
  move between passes. Options: center yard/palm/street (yard), turn time 2-12 s (4), direction, trail, targets 0-6 (3), target size, beam width, range rings.
- **Must hold:** pure functions of time in any order; older effects byte for byte; flash limits at Speed 1-3; packets travel only along links; splits and meetings happen;
  every pole is swept once per turn; targets stay in the yard; all layouts, 4-200 rods; under 10 ms per frame at 200 rods.
