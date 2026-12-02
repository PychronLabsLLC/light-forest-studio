# Ready for the real show

Asked for by Jake 2026-12-01 ("do the stuff needed for the real show"); details are Claude's calls.

- **Show Check** (File menu and a button in the export dialog): renders every frame of the project off the main thread and lists, per segment, estimated peak and average amps,
  the busiest rod's amps, and flashing (yard-wide rises of 10% and the share of pixels flashing over 3 times in one second). Warns over 3 rises, over 15% of pixels, over
  the supply's amps (80% of it as the limit), or over the per-rod limit. Joins between segments count. Nothing is changed or blocked: it advises.
- **Power settings:** milliamps per color at full (20), volts (5), supply amps (empty = no limit). An estimate, before the controller's own gamma or limits.
- **Sound delay:** 0-1000 ms, export only. Sound that reaches people late (FM, speakers) is matched by starting the lights later. Rounded to whole frames.
- **Pole numbering** for the grid along the fence: row by row (default) or back and forth. Changes rod order, so wiring, export and groups.
- **Live address warning:** if the controller's address is not on any network of this computer, Live says so (it still sends).
- **Older effects:** measured; only `layers` with thin, fast layers exceeds the limit. Frames are left as they are; Show Check warns.
- **Show-night guide:** `docs/SHOW.md`.
- Existing projects and frames unchanged.
