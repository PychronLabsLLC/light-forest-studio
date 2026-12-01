# Music sync and moving shapes: what exists

Research subagent, 2026-12-01. Sources checked by the subagent from repositories and docs. Nothing was run; no analyzer tested.

## Finding
- xLights 2026.21 (installed) already does tempo, chords, onsets, pitch contour and stems ([README](https://github.com/xLightsSequencer/xLights/blob/master/README.txt)).
- No open-source generator found that draws volumetric shapes on arbitrary sparse points. Studio's own (x, y, height, time) effects already sample that way.
- So: reuse analysis tools and shape math, not a show generator.

## Worth using
| Tool | Does | License | How it plugs in |
|---|---|---|---|
| [xLights](https://github.com/xLightsSequencer/xLights) | Tempo, onsets, chords, stems | GPL-3 | Read timing tracks from a .xsq file |
| [Inigo Quilez SDFs](https://iquilezles.org/articles/distfunctions/) | 3D shapes, blends, twists | MIT snippets | Port to JS |
| [beat_this](https://github.com/CPJKU/beat_this) | Beats, downbeats | MIT code and weights | [ONNX, 191 MB](https://huggingface.co/musetric/beat-this-onnx) or Python |
| [wavesurfer.js](https://github.com/katspaugh/wavesurfer.js) | Waveform in the timeline | BSD-3 | Renderer library |
| [Meyda](https://github.com/meyda/meyda) | Loudness, bands, flux | MIT (quiet since 2024) | JS library |
| [LinkSeg-web](https://github.com/elicwhite/LinkSeg-web) | Verse/chorus/bridge | MIT code, CC-BY weights | Small ONNX, unproven |

Avoid or study only: madmom and MTG models (non-commercial weights), Essentia.js (AGPL), LedFx (no 3D effects), MoonLight (3D cubes, separate
app), Chromatik/LX (true 3D points, but not open source; $25K limit on the free license), Butterchurn/projectM/Hydra (2D).
Not verified: Jinx, Glediator, Fadecandy, MadMapper volume mapping.

## What the rods can show
Rods are 4.4-5.1 ft apart, pixels 4 in apart vertically. Spheres at random spots: 2 ft radius misses every rod 50% of the time; 4 ft, 2%; 6 ft, never (median 4 rods).
- Good: tilted planes, height fields, 6-12 ft domes, vertical sheets, yard-wide helices (radius 10 ft or more).
- Marginal: 4-6 ft blobs; rings with a tube of 2.5 ft or more.
- Poor: small cubes, text, fine noise, thin vertical walls.

## Directions
- **A. Import xLights timing, native shapes (recommended first).** No new dependency. Manual step; tempo is a fixed grid, drifts on live recordings, no downbeats.
- **B. Analysis in the app** (Meyda, beat_this ONNX, optional LinkSeg). One click, no Python. 191 MB model, more work.
- **C. Python sidecar.** Most choice, hardest to package.

One JSON format for all: beats, downbeats, sections, onsets, envelopes at 25 ms.
Limits to design around: segment speed scales time, so music needs unscaled show time; dragged segment edges snap to 0.5 s.

## Shape ideas
Downbeat dome; phrase plane (tilts per beat); bass metaballs; chorus double helix; breathing torus; drum split (kick floor, snare mid, hats top); melody ribbon; drop morph.

## First spike (about a day, throwaway)
One song, hand-marked downbeats, downbeat dome plus beat-stepped plane. Pass: beats within 50 ms, and someone unprompted names the shape.

## Risks
"MIT" often covers code only. Beat tracking fails on some genres: plan manual nudge and half/double tempo. Speaker/FM delay needs one calibrated offset.
