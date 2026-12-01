# Accurate Preview and Live Output Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Preview, export and live controller output use identical frame bytes, the preview shows them faithfully, and the app can drive a DDP or E1.31 controller while designing.

**Architecture:** A shared `frame.js` turns engine output into wiring-order bytes. A shared `clock.js` holds playback time. The renderer draws those bytes and, while Live is on, sends them over IPC to a `LiveOutput` object in the main process, which owns the UDP socket.

**Tech Stack:** Electron 33, three.js 0.128, plain JavaScript, Node `dgram`, `node:test`.

**Spec:** `docs/superpowers/specs/2026-11-30-accurate-preview-live-output-design.md`

## Global Constraints

- No new runtime dependency. Effect math in `src/shared/engine.js` unchanged. Exported data stays linear.
- Shared modules load in browser and Node, using the same UMD wrapper as `engine.js`.
- Wiring: rod order, then node 0-49 (25 up the street side, 25 back down), 150 channels per rod, RGB.
- The app never sends unless the user turned Live on. Tests send only to 127.0.0.1.
- The folder is not a git repository. Where a task says "Checkpoint", commit if a repository exists by then; otherwise
  copy `src`, `test`, `package.json` and `README.md` to `<scratchpad>/checkpoints/task-N/`. Never run `git init` unless Jake says so.
- Electron tests use their own `userData` folder, never the user's.

## Review Focus

1. Autosaved or older project lacks `render.previewCurve` or other render fields: preview must use defaults, not go black. (Task 5)
2. Live turned off while the address lookup is pending: nothing may be sent afterwards. (Task 7)
3. Segment length not a multiple of the frame time, or fade longer than half the segment: no NaN, no index past the last frame. (Task 2)
4. Blank or padded address, or E1.31 universes past 63999: Live refuses with a reason. (Task 7)
5. Grid layouts whose rod count differs from the requested count: live channel count follows the real rods. (Task 9)

---

### Task 1: Golden frames for all 16 effects

**Files:** Create `test/golden.test.js`, `test/golden.json`, `test/make-golden.js`. Modify `package.json` (`"test": "node test/run.js && node --test test/*.test.js"`).

**Interfaces:** Produces `golden.json`: `{ [fx]: sha256hex }`, and `goldenHash(fx)` exported by `make-golden.js`.

- [ ] **Step 1:** Checkpoint as `task-0` (untouched original).
- [ ] **Step 2:** Write `make-golden.js`. `goldenHash(fx)` hashes `renderSegment(eng, {fx, seconds: 4, opts: {}}, 10, 25, 0)` from today's exporter, on a fresh 40-rod engine. Running it as a script writes `golden.json`. Run it once, now.
- [ ] **Step 3:** Test: for each of the 16 `FX`, `assert.equal(goldenHash(fx), golden[fx])`; `assert.equal(Object.keys(golden).length, 16)`.
- [ ] **Step 4:** Run `npm test`. Expected: PASS. Temporarily change one constant in `engine.js`, see it FAIL, restore.
- [ ] **Step 5:** Checkpoint.

### Task 2: Shared frame function

**Files:** Create `src/shared/frame.js`, `test/frame.test.js`.

**Interfaces:** Produces `LFFrame` (browser) / module exports:
- `frameCount(seconds, frameMs): number` = `max(1, round(seconds*1000/frameMs))`
- `frameIndex(localSeconds, seconds, frameMs): number`, clamped to `[0, nf-1]`, floor with `+ 1e-6`
- `fadeLevel(f, nf, fadeSeconds, frameMs): number` in 0..1
- `renderFrame(eng, seg, segStart, f, render, out: Uint8Array): Uint8Array`, where `render` is `{frameMs, fade, dim}`. Calls `eng.setOpts` with defaults merged and `eng.render`. Writes wiring order into `out` (length `eng.NP*3`).

Wiring from engine order: node `n < 25` is strand 0, level `n`; otherwise strand 1, level `49-n`.

- [ ] **Step 1:** Write failing tests:
```js
eq(frameCount(1.01, 25), 40); eq(frameCount(0.001, 25), 1);
eq(frameIndex(0.075, 1, 25), 3); eq(frameIndex(1, 1, 25), 39); eq(frameIndex(-0.01, 1, 25), 0);
eq(fadeLevel(0, 40, 0, 25), 1);
eq(fadeLevel(0, 40, 0.5, 25), 0); eq(fadeLevel(10, 40, 0.5, 25), 0.5);
eq(fadeLevel(20, 80, 0.5, 25), 1); eq(fadeLevel(79, 80, 0.5, 25), 0);
for (let f = 0; f < 40; f++) ok(fadeLevel(f, 40, 5, 25) >= 0 && fadeLevel(f, 40, 5, 25) <= 1);
eq(fadeLevel(0, 1, 0.5, 25), 0);
```
  Plus: `renderFrame` into the same `out` returns that object; at fade 0, rearranged to Glediator rows, it equals the matching slice of today's `renderSegment` for all 16 effects at frames 0, 37 and 159; glow 0.1 at fade level 0 gives all zeros.
- [ ] **Step 2:** Run `node --test test/frame.test.js`. Expected: FAIL, module missing.
- [ ] **Step 3:** Implement. No allocation per call beyond the merged options object.
- [ ] **Step 4:** Run `npm test`. Expected: PASS. Checkpoint.

### Task 3: Export through the shared function

**Files:** Modify `src/shared/exporter.js` (`renderSegment`, `buildXsq`), `test/run.js`, `test/make-golden.js`. Test `test/export.test.js`.

**Interfaces:** `renderSegment(eng, seg, tStart, render): Buffer` (the `render` object replaces `frameMs, dim`). Update its callers, including `goldenHash`. The Task 2 parity test changes to compare with `golden.json` hashes, since the old renderer no longer exists after this task.

- [ ] **Step 1:** Write failing tests: `.gled` bytes equal `renderFrame` rearranged, with fade 0.5 and dim 0.05; the first and last frames of a faded segment are all zeros; the `.xsq` contains `T_TEXTCTRL_Fadein=0.00,T_TEXTCTRL_Fadeout=0.00` even when `render.fade` is 0.5.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. In `run.js` set `P.render.fade = 0`; `EXPECT` and `golden.json` must not change.
- [ ] **Step 4:** Run `npm test`. Expected: PASS. Checkpoint.

### Task 4: Playback clock and audio loop

**Files:** Create `src/shared/clock.js`, `test/clock.test.js`, `test/e2e/audio.js`. Modify `src/renderer/index.html` (script tags for `frame.js`, `clock.js`), `src/renderer/app.js` (`frame`, `syncAudio`). Add `"test:e2e"` to `package.json`, running each `test/e2e/*.js` with `electron`.

**Interfaces:** Produces `LFClock.advance(state, nowMs): {pt, wrapped}`. `state = {pt, last, playing, mode: 'seg'|'all', segStart, segSeconds, total, audioTime: number|null}`. `dt` is capped at 0.1 s. `audioTime` wins in `'all'` mode while playing. At `pt >= total`, `pt = 0` and `wrapped = true`. In `app.js`, `tick(now)` is the only caller and is called from both the display loop and (Task 9) the live timer.

- [ ] **Step 1:** Write failing unit tests: playing 10.00 to 10.016 s of wall time adds 0.016; paused adds 0; a 5 s gap adds 0.1; `'all'` with `audioTime: 2.3, total: 2` gives `{pt: 0, wrapped: true}`; `'seg'` at the segment end returns to `segStart` with `wrapped: false`.
- [ ] **Step 2:** Run. Expected: FAIL. Implement. Run. Expected: PASS.
- [ ] **Step 3:** Wire in `app.js`. On `wrapped`: `audio.currentTime = 0`, then play. `audioTime` is null when audio is paused, ended or absent. `syncAudio` never seeks past `audio.duration`.
- [ ] **Step 4:** `test/e2e/audio.js`: 2 s sequence with a generated 6 s WAV, then with a 1 s WAV. Sample `__lf.pt` every 100 ms for 7 s. Assert at least 2 wraps each, and no run of 5 equal samples.
- [ ] **Step 5:** Run `npm run test:e2e`. Expected: PASS. Checkpoint.

### Task 5: Faithful preview

**Files:** Modify `src/renderer/app.js` (materials, `frame`, settings), `src/renderer/index.html` (Rendering fieldset), `src/shared/defaultProject.js` (`render.previewCurve: 1`). Create `test/e2e/preview-color.js`.

**Interfaces:** `renderSettings(project): {frameMs, fade, dim, previewCurve}` in `app.js`, merged over the `LFDefaultProject().render` defaults. Preview bytes live in `frameBytes: Uint8Array`, rebuilt by `buildScene`. `__lf` also exposes `frameBytes` and `eng`.

- [ ] **Step 1:** Write the failing e2e test: at curve 1, `#ff8000`, one color, `sweep`, glow 4, paused at 4 s, in each of the 4 views. Project every lit pixel (peak byte over 60) to the screen, read the canvas there, skip pixels hidden by a rod (screen under 25% of the LED peak). Assert at least 95% of the rest are within 10 degrees of the LED hue and that at least 20 pixels were sampled. Also: at brightness 0.2 the mean sampled luminance is lower than at 1. Also: with `previewCurve` deleted from the autosaved project, the canvas is not black. Also: `frameBytes` equals `LFFrame.renderFrame` for the same segment and index.
- [ ] **Step 2:** Run `npm run test:e2e`. Expected: FAIL on Overhead hue.
- [ ] **Step 3:** Implement. Both point materials use `CustomBlending`, `MaxEquation` and `premultipliedAlpha: true`. The color attribute comes from `frameBytes`, reordered to engine order, through a 256-entry table `(i/255) ** (1/curve)`. LED content is recomputed only when the segment, frame index or project changes; camera and drawing stay at display rate. Replace the hardcoded 0.035 with the project glow.
- [ ] **Step 4:** Setting: label "Preview brightness curve (1 = off)", `id="sCurve"`, number, min 1, max 2.8, step 0.1, clamped on Apply.
- [ ] **Step 5:** Run both test commands. Expected: PASS. Look at screenshots of the 4 views. Checkpoint.

### Task 6: Packet builders

**Files:** Create `src/main/packets.js`, `test/packets.test.js`.

**Interfaces:**
- `ddpPackets(bytes: Uint8Array, seq: 1..15): Buffer[]`
- `e131Packets(bytes, {startUniverse, cid: Buffer(16), seqs: Map<universe, 0..255>, terminate: boolean}): {universe, buffer}[]`, advancing `seqs`

- [ ] **Step 1:** Read the DDP specification (3waylabs.com/ddp) and ANSI E1.31-2018 packet tables. Confirm the values in Step 2; if the specification differs, follow it and note that in the test.
- [ ] **Step 2:** Write failing tests for 6000 bytes. DDP: 5 packets; data lengths 1440 x4 then 240; byte 0 is `0x40`, last is `0x41`; byte 1 is seq; byte 2 is `0x0B`; byte 3 is 1; offset is big-endian at 4; length big-endian at 8; payloads join to the input. E1.31: 12 packets, 638 bytes except the last, which carries 390 channels; `ASC-E1.17` at 4; CID at 22; source name at 44; priority 100 at 108; sequence at 111; options at 112 (`0x40` when terminating); universe big-endian at 113; property count big-endian at 123 (channels + 1); start code 0 at 125; payload from 126. Sequence wraps 255 to 0. The DDP case also covers exactly 1440 bytes (one packet, push set).
- [ ] **Step 3:** Run, see FAIL, implement, run `npm test`. Expected: PASS. Checkpoint.

### Task 7: LiveOutput

**Files:** Create `src/main/liveOutput.js`, `test/live.test.js`.

**Interfaces:** `class LiveOutput extends EventEmitter`, constructor `{cid, ports: {ddp: 4048, e131: 5568}, lookup, silentMs: 10000, now}` (ports, lookup and times injectable).
- `start({ip, protocol, startUniverse, frameMs}): Promise<void>`, rejects with a plain reason
- `frame(bytes: Uint8Array): void`; `stop(): Promise<void>`, idempotent
- `state: {status: 'off'|'sending'|'error', reason: string}`; emits `'state'`

- [ ] **Step 1:** Write failing tests with a local UDP receiver on a random port:
  - Both protocols: 20 random frames arrive byte for byte.
  - `stop()` sends 3 zero frames of the last length; E1.31 then sends 3 terminated packets per universe; nothing follows.
  - `stop()` during a pending lookup: `start` settles, nothing is ever sent, status `off`.
  - `''`, `'   '` and a failed lookup reject with "Controller address not found" in the reason; `' 127.0.0.1 '` works.
  - `startUniverse: 63999` with 6000 bytes: status `error`, "universe" in the reason, nothing sent.
  - A send error gives `error`; the next successful send gives `sending`.
  - Renderer silence: the last frame repeats every `frameMs`; after `silentMs` black is sent and status is `off`.
- [ ] **Step 2:** Run. Expected: FAIL. Implement. Only the newest frame is kept.
- [ ] **Step 3:** Run `npm test`. Expected: PASS. Checkpoint.

### Task 8: Main process wiring

**Files:** Modify `src/main/main.js`, `src/main/preload.js`. Create `test/e2e/live-lifecycle.js`.

**Interfaces:** Preload adds `liveStart(cfg): Promise<{ok, reason?}>`, `liveStop(): Promise<void>`, `liveFrame(bytes)` (one-way), `onLiveState(cb)`. The CID is saved in `userData/live-cid`. Environment variables `LF_TEST_DDP_PORT` and `LF_TEST_E131_PORT` override ports, only when `app.isPackaged` is false.

- [ ] **Step 1:** Write failing e2e tests, each launching the app as a child process with a local receiver: after `liveStart` and frames, each of `liveStop`, window close, quit, reload and renderer crash (`forcefullyCrashRenderer`) ends with 3 black frames. Quit completes within 2 s, also when the target does not answer.
- [ ] **Step 2:** Implement. `liveStart` calls `setBackgroundThrottling(false)`; stopping restores `true`. `before-quit` is deferred once for `stop()`, capped at 500 ms. Use `render-process-gone` and `did-start-navigation` (main frame, not in-page). Replace `showMessageBoxSync` with the asynchronous `showMessageBox`, keeping the Save, Discard and Cancel behavior.
- [ ] **Step 3:** Run both test commands. Expected: PASS. Checkpoint.

### Task 9: Live button and sender

**Files:** Modify `src/renderer/index.html`, `src/renderer/app.js`, `src/renderer/styles.css`. Create `src/shared/ticker.js`, `test/ticker.test.js`, `test/e2e/live-ui.js`.

**Interfaces:** `LFTicker.create({intervalMs, now, setTimeout, clearTimeout, onTick}): {start, stop}`. Drift-corrected: the next tick is due at `start + n*interval`; if late by more than one interval, skip missed ticks and do not burst.

- [ ] **Step 1:** Write failing ticker tests with a fake clock: 400 ticks in 10 s at 25 ms; one 200 ms stall produces one tick, then resumes on the grid; `stop` prevents further ticks.
- [ ] **Step 2:** Implement. While Live is on, `onTick` calls `tick(now)`, renders the frame into `frameBytes` and calls `api.liveFrame(frameBytes)`, also when paused.
- [ ] **Step 3:** Button `id="btnLive"` before Settings, hidden without `api`. Text "Live: off", "Live: sending", "Live: error" followed by the reason. Tooltip: protocol and address. Off at launch. New and Open stop Live first. Settings Apply: if controller, layout or frame time changed, stop, apply, then start again.
- [ ] **Step 4:** e2e against a local receiver: received frames equal `renderFrame` for the paused frame; changing a slider changes received bytes; paused still sends; New turns Live off; a frame-time change sends black, then resumes; hex layout with 37 rods requested sends `eng.rods.length * 150` channels. Performance, 10 s at 25 ms and 40 rods: at least 39.5 fps; 99% of gaps under 40 ms; preview at least 55 fps; send rate repeated with the window hidden.
- [ ] **Step 5:** Run both test commands. Expected: PASS. Checkpoint.

### Task 10: README and real-tool check

**Files:** Modify `README.md`.

- [ ] **Step 1:** README: Live output (what it does, black on stop, limits on crash, do not run xLights output to the same controller at the same time), fades baked into frames, preview curve, `npm run test:e2e`.
- [ ] **Step 2:** Export the default show to a scratch folder and open it in xLights 2026.21. This uses computer control, so ask Jake first, and do not enable xLights output. Check: no load errors, 40 rods, the group, 18 segments. If Jake declines, report it as not verified.
- [ ] **Step 3:** Run `npm test && npm run test:e2e` one final time. Compare the result with every Acceptance line in the spec and report each as met, not met or not verified. Give Jake the real-rod checklist: wiring order, color order, fades, response to controls.
