# Yard map and rod groups

Status: approved by Jake 2026-12-01. Size: small to medium. First step of bringing in ideas from a choreography planner Jake pointed to (ideas only, no code copied).
**(call)** marks Claude's proposals.

- **Why:** choose which rods a segment uses. Cues, behaviors and voices, the later steps, all build on it.
- **Goals:** select rods on a map; save named groups; a segment can use one group; preview, Live and export agree.
- **Non-goals:** overlapping cues, new behaviors, notes, score pages, slow playback. **Anti-goal:** existing projects change in any way.

## Approaches
- **A. Mask (proposed):** the effect runs as today over the whole yard, and rods outside the group are unlit. Simple; every effect, setup and music included, works at once.
- B. Run the effect only on the group's rods, as if they were the yard. Beams and packets would stay inside the group, but every effect changes and tests multiply. Possible later.
- Dropped: groups as separate xLights models. Export already bakes frames, so it is not needed.

## Design
- **Data:** `project.groups = [{ id, name, rods: [index], layout }]` (layout: the one the group was made for), `segment.rods` (a group id; absent = all).
  Older projects have none and behave as before. Ids never change; names can.
- **Frame:** `renderFrame` clears rods outside the group to the unlit level (the unlit glow, faded as usual; setup effects to black). A missing or empty group means all rods **(call)**.
- **Yard tab (call):** the right panel gets two tabs, Segment and Yard. Yard holds the map, drawn as from the street with the street at the bottom: outline, palm, fence,
  numbered rods, lit rods outlined. Draw around rods to select; click toggles one. Buttons: Replaces, Adds, Removes, All, None. The count shows. Keyboard: Escape clears the drawing.
- **Groups:** name field and Save group (same name replaces it, after a question). Chips select a group's rods; rename and delete. A group used by a segment cannot be deleted; the
  message names the segments. Starter groups, made on request with one button: front, middle, back third (by distance from the street), left and right half.
- **3D preview:** selected rods get a ring on the ground while the Yard tab is open. Not drawn otherwise.
- **Segment:** a Rods list (All rods, then groups). The timeline block shows the group's name.
- **Layout change:** if rod count or positions change, groups keep their rod numbers, numbers past the end are dropped when used, and Yard shows a notice which names them; "Make starter groups" remakes the starters, "Keep as they are" dismisses it **(call)**.
- **Undo, save, autosave** cover all of it. Live follows without restarting.

## Acceptance
- A project without groups gives the same bytes as before for every effect (saved frames unchanged).
- With a group: rods outside are unlit, rods inside equal the unmasked frame, for all effects, at fade 0.5 and glow 0.1, in preview, Live and export.
- Drawing around rods selects exactly those inside the line, at any window size and pixel ratio; add, remove, all, none and click work.
- Save, rename, replace, delete (blocked when used), undo and reopening a project keep groups and segment choices. Malformed groups do not break anything.
- Layout change shows the notice; nothing crashes with fewer rods.
- Tests and pictures run in the background.
