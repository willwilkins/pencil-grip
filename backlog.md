# Backlog

Ideas, features, to-dos and open questions.

- **Status:** open / doing / done / dropped. Update it when it changes; don't delete items.
- **Priority:** top / high / medium / low / very low. Every item says why it has its priority. Re-rank when things change.
  - **top:** do next; other work depends on it, or the information is being lost.
  - **high:** blocks the next design or makes current values untrustworthy.
  - **medium:** needed for the design to progress, but waits on something else.
  - **low:** useful for the record; nothing waits on it.
  - **very low:** tidying up the history.

The table is sorted by priority. Finished items move to the Done table at the bottom.

| Priority | Item | Type | Status | Added | Why this priority | Notes |
|---|---|---|---|---|---|---|
| top | Record the results for test_v04, test_v06 and test_v07, and confirm their statuses | to-do | open | 2026-12-16 | The user's top priority. Without these results there is no evidence for which clearance works, and they fade from memory. | test_v04: not recorded whether it was printed (currently "designed"). test_v06 and test_v07 are marked "printed" because the planning chat speaks of their results; confirm. The test_v06 "v6 changes" notes were empty. |
| high | Resolve the test_v05 oversize question | question | open | 2026-12-16 | The fit can't be tuned until it's known why a 7.75 mm model printed "0.8-0.9 mm too large". | 2026-12-16: the test_v04 part of this is answered. Its saved clearance is 1 mm, but its bore was never linked to the equations, so it exported at 7.35 mm like test_v01 to v03. For test_v05, the exported mesh and the G-code both have a round 7.75 mm bore, so the oversize is not in the files. Next step: measure the printed test_v05 ring with calipers (item below), and record how the 0.8-0.9 mm was judged. |
| high | Measure the pencil and printed bores with calipers | to-do | open | 2026-12-16 | Raised from medium on 2026-12-16: it is now the only way to settle the test_v05 question. 7.5 mm also rests on three readings by an unrecorded method. | 2026-12-18: design_v01 (7.08 mm) and design_v02 (7.24 mm mean) measured with vernier calipers (0.02 mm graduations), and two pencils measured (across corners 7.44 to 7.48 mm; across flats 6.90 and 6.92 mm); see docs/measurements.md. Still to do: measure the test rings, especially test_v05. Digital or dial, 0.02 mm resolution is fine. Measure the pencil across corners and across flats, and each printed bore. The bores are round, so the pencil touches only at its corners. Record in docs/measurements.md. |
| medium | Find the cause of stringing (temperature tower, retraction test) | to-do | open | 2026-12-16 | Needed for design_v03. | 2026-12-18: trimming design_v02 removed most of it, and a pencil fitted; a little stringing was left. Also try drying the filament and lowering the nozzle temperature by 5-10 C. |
| medium | Model prototype design_v03 with thinner walls | to-do | open | 2026-12-16 | The next design step. The design_v02 retest is done (2026-12-18). | 2026-12-18: the user prefers a plain cylindrical design to design_v02's two-prong top (see decisions.md). Which version to copy forward is not decided. |
| medium | Reduce print time | feature | open | 2026-12-16 | An ongoing goal, tackled through design_v03's thinner walls rather than on its own. | design_v01 took 1.5 h, design_v02 1 h 10 min. |
| medium | Move printer timelapse videos into videos/ folders | to-do | open | 2026-12-16 | Videos that aren't backed up can be lost. They may also show which tests were printed and when, which helps the top item. | One videos/ folder per version; record file names in log.md. Back them up separately. |
| low | Find out why the test bases are 0.64 mm thick when base_thickness says 1.28 mm | question | open | 2026-12-16 | Only matters if base thickness becomes important; the bore is what affects the fit. | From test_v02 onwards the equations give 1.28 mm, but every exported test floor is 0.64 mm. The floor dimension is probably not linked to base_thickness either. |
| low | Check where the design_v02 stopper really is | question | open | 2026-12-16 | Useful for the record and for design_v03; nothing waits on it yet. | The notes say "stopper 40 mm in". The mesh has a lower bore to 42.36 mm, a cone to 48.72 mm, a solid stopper to 50.0 mm, then the upper bore to 100 mm. |
| low | Find the printed and tested dates for each version (Bambu Lab print history) | question | open | 2026-12-16 | Nice to have for the record; nothing waits on it. | Only approximate designed dates (file times) are known at present. |
| low | Find out why no sliced file was saved for test_v01 and test_v02 | question | open | 2026-12-16 | Explains a gap in the record; nothing waits on it. | test_v01 has only an unsliced Bambu Studio project (`pencil_grip_test_v1.1.3mf`); test_v02 has none. |
| low | Clearance 0 with a small internal bump at the end to hold the pencil | idea | open | 2026-11-06 (approx.) | Only needed if a plain clearance fit fails. | From the design_v02 notes. |
| very low | Two-prong grip with a bore that is larger at the base and slightly smaller towards the top, so the prongs hold the pencil | idea | open | 2026-12-18 | The user prefers the plain cylindrical design, so this is only a fallback. | A possible fix for design_v02's prongs splaying apart when the pencil goes in. |
| very low | Find out what test_v05, test_v07 and design_v01 were based on | question | open | 2026-12-16 | Tidies up the history; doesn't affect the design. | "Based on" is "not recorded" for these three. |

## Done

| Priority | Item | Type | Status | Added | Why this priority | Notes |
|---|---|---|---|---|---|---|
| high | Trim the strings off prototype design_v02 and retest the fit | to-do | done | 2026-12-16 | Decided what design_v03 has to fix. | Done 2026-12-18. Photographed with strings 2026-12-17, trimmed and photographed 2026-12-18. A pencil now fits, but it splays the two prongs apart. Bore 7.12, 7.24, 7.36 mm. Not taken forward. |
| low | Keep the tolerance and cut a U-shaped slot down the tube so it can stretch | idea | dropped | 2026-11-06 (approx.) | Only needed if a plain clearance fit fails. | From the design_v02 notes. Dropped 2026-12-18: design_v02's slotted top splayed apart when the pencil went in, and the user prefers a plain cylinder. |
| high | Measure bore, walls and height of every version from its exported 3MF mesh | to-do | done | 2026-12-16 | Gives the geometry that was actually printed. | Done 2026-12-16 (read-only). Results are in each log.md and docs/measurements.md. |
| low | Copy each version's settings (pencil, clearance, hole_comp, walls, height) from its SOLIDWORKS global variables into log.md | to-do | done | 2026-12-16 | The values are stored in each .SLDPRT; the mesh matters more. | Done 2026-12-16 by reading the saved .SLDPRT files as raw bytes (not opened in SOLIDWORKS). |
| low | Find out the test_v03 height | question | done | 2026-12-16 | Useful for the record. | 9.6 mm (60 layers of 0.16 mm), from both the equations and the mesh. |
