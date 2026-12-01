# Music in Studio, and the "Trucks" show

Status: approved by Jake 2026-12-01. Size: a project, medium. Items marked **(call)** are Claude's proposals.

## Intent
Jake wants a light show for the song "Trucks", with geometric shapes moving among the poles in time with the music. Chosen approach: music
built into Studio, so preview, Live and export stay in step and the next song can reuse it.

## Facts
- Clip: `media/trucks.wav` (git-ignored), 255.644 s, 44.1 kHz stereo: Jake's track without its first 80 s. It is episode audio, so parts
  may be speech. Measured: one steady grid, 129.86 BPM, beat at 0.430 s, within 14 ms from 0:24 to the song's end (3:14) except two unclear spots
  (1:28-1:40, 2:08-2:20). Downbeat not determined.
- Rods: about 4.6 ft apart, 25 heights 4 in apart. Shapes must be large (6 ft or more across, or planes, shells, helices).
- Segment times are seconds; `frame.js` rounds each segment to whole frames and multiplies effect time by segment speed.

## Goals
- Analyze a chosen audio file in the app: tempo, beat grid, loudness envelopes. Adjust by hand.
- Seven beat-driven shape effects. A finished "Trucks" sequence.
## Non-goals
Tempo changes inside one song, automatic downbeat, sections or choreography for other songs, stems, chords, live microphone input, audio editing
in the app, FM delay compensation, downloading music.
## Anti-goals
- Lights drift from the beat during the song.
- Full-yard flashing faster than 3 per second (photosensitivity).
- Song audio, lyrics or film imagery in the repository.

## Approaches
- **A. Music in Studio. Chosen by Jake.** Most work, reusable, shapes land on beats.
- B. Existing effects cut on bars. Faster; shapes do not follow the beat.
- Dropped: reading xLights timing tracks. A fixed tempo track there fits worse than the measured grid.

## Design

### Music data
`project.music` (absent = no music; older projects unchanged):
`{ bpm, firstBeat, downbeat (0-3), beatsPerBar: 4, env: { fps: 40, low, high, rms } }`. Envelopes are base64 bytes, one per 25 ms.
Beat number at show time t: `(t - firstBeat) * bpm / 60`. A beat is a downbeat when `(beat - downbeat) mod 4 = 0`. Show time is audio time.
Without music data, effects assume 120 BPM, first beat 0, and level envelopes.

### Analysis **(call)**
- Plain JavaScript, no new dependency. Main reads the file; the renderer decodes with Web Audio; a pure module `analyze.js` does spectral
  flux, a tempo search over 70-180 BPM, and a constant grid fit. It must not freeze the UI over 100 ms (worker or chunks).
- Settings, Audio: "Analyze" button; fields BPM, first beat (s), downbeat 1-4; buttons half, double, nudge -10/+10 ms. Result is applied with Settings.
- Choosing another audio file clears `music`. Analysis never overwrites hand edits without pressing Analyze.
- Undo covers it. Autosave and the project file store it (about 30 KB for 4 minutes is acceptable).

### Timeline **(call)**
Beat ticks (downbeats stronger) on the ruler when zoomed in enough. With music data, dragging a segment edge snaps to bars, with the edge
rounded to a whole frame. Hold Alt for the old 0.5 s snapping. Only the dragged edge snaps; other edits (add, duplicate, typed seconds, frame time)
do not. A "Snap to bars" button re-snaps every edge to the nearest bar from absolute time, so error is at most half a frame and never
accumulates; no segment gets shorter than one bar. It is undoable, and is the fix after changing the downbeat.

**Loop segment plays audio (call)** when the project has music data, seeking back at each wrap, so a segment can be tuned by ear. Projects with
audio but no music data keep today's behavior (audio only in Whole sequence).

### Effects
`src/shared/music.js`, same module style as `setup.js`. Effects use unscaled show time, so Speed is hidden. Color comes from the starting color;
Brightness applies; unlit glow and fades apply as for show effects. All are pure functions of time, so any frame can be rendered alone.

| Effect | Motion |
|---|---|
| `mu_beams` | Two headlight cones sweep in from the fence toward the street over the segment, brightness follows loudness |
| `mu_convoy` | Four 6-8 ft blocks roll across the yard, one step per beat with a fast ease (first quarter of the beat), blocks alternate two hues |
| `mu_dome` | Shell bursts from a rod-anchored center on each downbeat, radius 2 to 25 ft over one bar, thickness follows low band, hue changes per bar |
| `mu_plane` | Tilted plane turns 1/16 per beat with ease; full turn in 4 bars |
| `mu_helix` | Two strands, radius 12 ft, one turn per bar, brightness follows high band |
| `mu_shell` | Full-yard color wash, pulse on each beat falling to 35% (about 2.2 pulses per second) |
| `mu_tail` | Red lines drift to the fence, one per bar, dimming over the segment |

Center for convoy, dome, helix: the yard middle (`bounds.cx, cy`); dome center moves to the next of six fixed rods each bar.

### The Trucks sequence
A committed script `tools/make-trucks.js` writes `media/trucks.lightforest.json` (git-ignored) from the clip's analysis and a storyboard.
The song is clip time 0:00 to 3:14
(Jake). The script cuts `media/trucks-show.wav` as the clip's first 194.0 s, sample-exact, with no start cut, so show time equals clip time.
The time before the first downbeat is a short pickup in the first segment. Downbeat defaults to 0 until Jake says otherwise. Fixing it
later: set the downbeat in Settings, then Snap to bars. The script refuses to overwrite an existing project file unless told to. Fade is 0 **(call)**,
so a change on a bar stays sharp.

The first 24 s are quiet and the measured beats there sit about 130-160 ms early, near a third of a beat: probably a shuffle feel, not a different
grid. **(call)** Use the same grid there, and have the beams follow loudness rather than beats, so it cannot look off-beat.

Storyboard, 104.7 bars, changes on bars (bar lengths as whole frames): beams 16 (to 0:30), convoy 16, dome 12 (to 1:21), plane 4, convoy 8,
dome 8, helix 6 (to 2:09), plane 6 (to 2:20), helix 5, shell 4, helix 4, shell 4 (to 2:52), dome 4 (to 2:59), tail the rest (to 3:14, ends with the audio).

## Acceptance
- "Snap to bars" after a downbeat change puts every edge on a bar; undo restores it. Loop segment audio wraps at least twice in sync within 50 ms.
- Synthetic click tracks at 78, 120, 129.86 and 168 BPM, with noise: BPM within 0.05, phase within 10 ms. Real clip: 129.86 within 0.05, phase
  within 15 ms modulo one beat. Analysis of 4 minutes finishes in 15 s on this Mac, UI stays responsive.
- Beat effects change on the frame nearest each beat, at 25 and 50 ms, at the start and end of a 3-minute show.
- With fades off, each effect lights at least 1 rod at all times, except gaps between dome bursts; full-yard brightness never pulses over 3 times a second (above 180 BPM the pulse skips beats).
- Export, preview and Live bytes identical. xLights rendering of the Trucks show matches the app byte for byte, with audio attached.
- 16 golden hashes and setup tests unchanged. Live still meets 39.5 fps with the heaviest effect at 40 rods.
- Jake watches it: beats look on time; shapes are recognizable from the street.

## Left to the builder
FFT implementation, UI layout, easing curves, exact widths and hues, test file layout.
