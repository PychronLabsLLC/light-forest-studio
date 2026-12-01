# Accurate preview and live controller output

Status: approved by Jake 2026-11-30. Size: a project, medium.
Items marked **(call)** are Claude's proposals. The rest is what Jake asked for or chose, or measured fact.

## Intent

Jake designs Light Forest sequences for pixel rods in the yard. Two wants:

1. Preview must be accurate and stay smooth and fast. The controller can render 40 fps; the app need not match that.
2. The app sends directly to a controller that also works with xLights, used for **designing live**: move a
   control, see the rods change. It is not for running the show.

## Today (measured 2026-11-30, M5 Pro, Electron, 40 rods)

- Preview: median 8.3-8.4 ms per frame for all 16 effects. One 87 ms hitch, cause unknown. Engine math: 0.05-0.33 ms median.
- No network code. Controller settings (IP, DDP or E1.31, start universe) only feed `xlights_networks.xml`.
- Preview and export share effect math but differ:
  - Additive sprites wash colors out: orange LED (255,149,34) reaches about (255,255,114-194) in Overhead.
  - Preview hardcodes unlit glow 0.035. Export uses `render.dim`, default 0.
  - Export has xLights fades (`render.fade`, default 0.5 s). Preview has none.
  - Preview time is continuous. Export steps by `render.frameMs`.
- Bug, reproduced: in whole-sequence mode with audio longer than the sequence, playback sticks at 0:00.
- The regression test covers 4 of 16 effects, 2 s each.

## Goals

- One shared frame function produces the 8-bit RGB bytes used by preview, export and live output.
- Preview hue matches LED hue (see Acceptance).
- Live output over DDP or E1.31, on and off from the main window.
- Audio loop fixed; all 16 effects covered by tests.

## Non-goals

Scheduling, unattended playback, automatic crash recovery, FSEQ, sending audio to the controller, controller discovery or
configuration, multicast E1.31, several controllers, new effects.

## Anti-goals

- Rods and screen disagree about which frame they show.
- The app sends to a controller without the user turning Live on.
- Live output makes the editor feel slow.

## Constraints

- Electron 33, three.js 0.128, plain JavaScript, no new runtime dependency (Node `dgram`).
- Effect math in `engine.js` unchanged. Exported data stays linear.
- Wiring as in README: channel 1 is Rod 1 pixel 1; 25 up the street side, 25 back down; 150 channels per rod.
- Controller model unknown, so both protocols are supported **(call)**.
- Folder is not a git repository: this document is not committed.

## Approaches

- **A. Preview sends its own frames. Chosen by Jake.** One clock, rods match screen, least code. Heavy UI work can make rods stutter.
- B. Separate sender with its own engine and clock. UI hitches never reach rods, but state must be synchronized and can
  drift. Better for running shows.
- Dropped: routing through xLights. Every tweak would need a re-export and render.

## Design

### Shared frame function

New module in `src/shared`, loadable in browser and Node like `engine.js`.

- Input: engine, segment, segment start, local frame index, render settings. Output: one `Uint8Array` in wiring order
  (rod, then node 0-49), with no per-frame allocation.
- `fps = 1000/frameMs`; `nf = round(seconds*fps)`; local frame `f = clamp(floor(local*fps + 1e-6), 0, nf-1)`.
  Effect time is `segStart + (f/fps)*spd`, as in export today.
- Fade **(call)**: linear, per segment, `F = fade*fps` frames.
  `level = F > 0 ? min(1, f/F, (nf-1-f)/F) : 1`. Glow fades too. Applied in both playback modes.
- Byte = `clamp(round(value * level * 255), 0, 255)`, where value already includes glow.
- Exporter uses it, then reorders wiring order into Glediator rows. The `.xsq` writes fades as 0.00 because fades are
  baked into the frames **(call)**. Fades can no longer be edited in xLights.

### Playback clock

- Playback time advances by wall clock in one function, not by display refresh.
- Camera movement and drawing run at display rate. LED content changes every `frameMs`.
- While Live is on, a drift-corrected timer produces and sends a frame every `frameMs`, also when paused (the current
  frame repeats) and when the window is hidden. Background throttling is disabled only while Live is on.
- Whole-sequence wrap also seeks audio to 0 and restarts it. If audio is shorter than the sequence, playback continues
  by wall clock and audio stays silent until the wrap.

### Preview color

- Preview reads the shared bytes.
- Overlapping glow no longer sums to a different hue. Suggested: max blending for cores and halos. Technique is left to
  the builder; Acceptance decides. Rods still hide pixels behind them.
- New setting "Preview brightness curve", 1.0-2.8, default 1.0 (no change) **(call)**. Screen value is
  `(byte/255)^(1/curve)` per channel. Affects the screen only, never export or live data. Jake tunes it against real rods.

### Live output

- Renderer sends frames to the main process by IPC. Main owns the socket. Newest frame wins; no queue.
- **DDP**: UDP 4048, 10-byte header, version 1, up to 1440 data bytes per packet, byte offsets from 0, push flag on the
  frame's last packet only, sequence 1-15 advancing per frame, destination ID 1. Data type follows the DDP specification
  for 8-bit RGB; builder confirms against the specification.
- **E1.31**: unicast UDP 5568, 510 channels per universe from the start universe (matches exported layout), priority 100,
  one sequence counter per universe, a CID stable across launches, source name "Light Forest Studio".
- Destination is the project's IP or hostname, resolved once when Live starts.

Controls **(call)**:

- Header button next to Settings with three states: "Live: off", "Live: sending", "Live: error" plus reason. UDP has no
  acknowledgement, so it never says "connected". Tooltip shows protocol and address. Hidden outside the desktop app.
- Off at every launch. Opening or creating a project turns it off, since the address may differ.
- Applying Settings while Live is on: if controller, layout or frame time changed, black goes to the old target, then
  Live restarts with the new settings.
- Invalid address or failed lookup: Live does not start. A send error shows the reason, keeps trying each frame, and
  returns to "sending" once sends succeed.

Stopping:

- Off, window close, quit, reload, or renderer crash sends 3 black frames for every channel last sent. E1.31 then sends
  3 packets per universe with the stream-terminated bit.
- Quit waits at most 500 ms for that. A crash of the main process or lost network cannot send black; what the rods do
  then depends on the controller.
- If the renderer goes silent (for example, a blocking dialog), main repeats the last frame. After 10 s it sends black
  and turns Live off. The save-on-close dialog must not block the main process while Live is on.
- Do not run xLights output to the same controller at the same time. README says so.

## Acceptance

- Golden frames captured from today's engine for all 16 effects (40 rods, fade 0), before any change, still match.
  The existing 4 reference hashes still match at fade 0.
- For the same segment and frame index, export, preview and live bytes are identical.
- Local UDP receiver reassembles DDP and E1.31 frames to exactly those bytes; stop yields black, and termination for E1.31.
- At 40 rods, Live on for 10 s to a local receiver: at least 39.5 fps at 25 ms; 99% of gaps under 40 ms; preview at least
  55 fps. Repeated with the window hidden for the send rate.
- Curve 1.0, one saturated color, wide sweep, each of the 4 views: at least 95% of sampled lit-rod core pixels are within
  10 degrees of the LED hue. Lower LED levels stay darker on screen.
- Sequence of 2 s with 6 s audio loops at least twice. Same with audio shorter than the sequence.
- Default show exports and opens in the installed xLights 2026.21 without errors, with rods and group placed as before.
- Jake checks real rods: wiring order, color order, fades, response to controls.

## Left to the builder

Module names, IPC details, blending technique, timer method, test file layout, button styling.
