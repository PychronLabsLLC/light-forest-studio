# Music and Trucks Implementation Plan

**Goal:** beat analysis in the app, seven beat-driven effects, a finished Trucks sequence. **Spec:** `docs/superpowers/specs/2026-12-01-music-trucks-design.md`.
Executed natively on branch `music`, test-first, one commit per task.

## Constraints
No new dependency. `engine.js`, golden hashes and setup tests unchanged. Song audio never committed. Tests send only to 127.0.0.1.

## Review Focus
1. Projects without `music`, or with malformed `music`, still preview and export.
2. Beats stay on the nearest frame at the end of a long show, at 25 and 50 ms.
3. Audio changed or cleared: stale beat data is dropped. Analysis cancelled or failed: nothing changes.
4. Very short or silent audio: Analyze reports a reason, no NaN.
5. Snap to bars with segments shorter than a bar, and the last edge.

## Tasks
1. `src/shared/analyze.js`: `analyze(Float32Array mono, sampleRate) -> {bpm, firstBeat, env:{fps, low, high, rms}}` (throws "No steady beat found" or
   "The audio is too short"). `test/analyze.test.js`.
2. `src/shared/music.js`: `LFMusic` = `{MUSIC, has, render(eng, seg, segStart, t, opts, ctx, out), beatAt, barTimes, snapTime, snapEdges, normalize}`;
   `ctx = {music, frameMs}`. Colors are floats 0-1 in engine order. `test/music.test.js`.
3. `renderFrame` uses it through `render.music`; exporter and `renderSettings` pass `project.music`. Fade and glow apply.
4. App: main `read-audio`, `analyze` (worker thread); Settings fields; ruler ticks; drag snapping; Snap to bars; loop audio; panel and effect list.
   `test/e2e/music.js`.
5. `tools/make-trucks.js`; run it. Real-clip acceptance in `test/trucks-check.js`, run by hand (needs the private clip).
6. README, full suites, speed with the heaviest effect, xLights byte check (ask Jake), fresh review.
