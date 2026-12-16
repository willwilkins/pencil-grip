# Backlog

Ideas, features, to-dos and open questions.

- **Status:** open / doing / done / dropped. Update it when it changes; don't delete items.
- **Priority:** top / high / medium / low / very low. Every item says why it has its priority. Re-rank when things change.
  - **top:** do next; other work depends on it, or the information is being lost.
  - **high:** blocks the next design or makes current values untrustworthy.
  - **medium:** needed for the design to progress, but waits on something else.
  - **low:** useful for the record; nothing waits on it.
  - **very low:** tidying up the history.

The table is sorted by priority.

| Priority | Item | Type | Status | Added | Why this priority | Notes |
|---|---|---|---|---|---|---|
| top | Record the results for test_v04, test_v06 and test_v07, and confirm their statuses | to-do | open | 2026-12-16 | The user's top priority. Without these results there is no evidence for which clearance works, and they fade from memory. | test_v04: not recorded whether it was printed (currently "designed"). test_v06 and test_v07 are marked "printed" because the planning chat speaks of their results; confirm. The test_v06 "v6 changes" notes were empty. |
| high | Trim the strings off prototype design_v02 and retest the fit | to-do | open | 2026-12-16 | Decides what design_v03 has to fix (stringing only, or the fit as well). design_v03 waits on it. | Photograph before and after trimming. If it fits, design_v03 only needs to fix stringing. |
| high | Resolve the test_v05 oversize question, including the test_v04 clearance ("0.1 -> 1mm") | question | doing | 2026-12-16 | If the model doesn't produce the bore its equations say, no clearance value in the logs can be trusted. | test_v05 printed 0.8-0.9 mm too large; it should have been 7.75 mm. The user suspects it can be checked from the test_v03 and test_v05 logs, or from the designs themselves. The 3MF measurement below should show the bores. |
| high | Measure bore, walls and height of every version from its exported 3MF mesh | to-do | doing | 2026-12-16 | Gives the geometry that was actually printed. This answers the oversize question and fills most of the missing settings. | Running in a separate session. It only reads the files. |
| medium | Measure the pencil and printed bores with calipers | to-do | open | 2026-12-16 | 7.5 mm rests on three readings by an unrecorded method. Every bore size depends on it, and it's quick to do. | Digital or dial, 0.02 mm resolution is fine. Record in docs/measurements.md. |
| medium | Find the cause of stringing (temperature tower, retraction test) | to-do | open | 2026-12-16 | Needed for design_v03, but the design_v02 retest comes first and shows whether trimming is enough. | Also try drying the filament and lowering the nozzle temperature by 5-10 C. |
| medium | Model prototype design_v03 with thinner walls | to-do | open | 2026-12-16 | The next design step, but it waits on the design_v02 retest. | Copy design_v02 forward first. |
| medium | Reduce print time | feature | open | 2026-12-16 | An ongoing goal, tackled through design_v03's thinner walls rather than on its own. | design_v01 took 1.5 h, design_v02 1 h 10 min. |
| medium | Move printer timelapse videos into videos/ folders | to-do | open | 2026-12-16 | Videos that aren't backed up can be lost. They may also show which tests were printed and when, which helps the top item. | One videos/ folder per version; record file names in log.md. Back them up separately. |
| low | Find out the test_v03 height | question | open | 2026-12-16 | Useful for the record; no current decision depends on it. | The notes say "increase height" but not to what. The 3MF measurement will probably answer it. |
| low | Copy each version's settings (pencil, clearance, hole_comp, walls, height) from its SOLIDWORKS global variables into log.md | to-do | open | 2026-12-16 | The values are already stored in each .SLDPRT. Because of the 5 Nov bore-update bug they may not match what was printed, so the 3MF measurement matters more. | Read only; don't re-save the parts. |
| low | Find the printed and tested dates for each version (Bambu Lab print history) | question | open | 2026-12-16 | Nice to have for the record; nothing waits on it. | Only approximate designed dates (file times) are known at present. |
| low | Find out why no sliced file was saved for test_v01 and test_v02 | question | open | 2026-12-16 | Explains a gap in the record; nothing waits on it. | test_v01 has only an unsliced Bambu Studio project (`pencil_grip_test_v1.1.3mf`); test_v02 has none. |
| low | Clearance 0 with a small internal bump at the end to hold the pencil | idea | open | 2026-11-06 (approx.) | Only needed if a plain clearance fit fails. | From the design_v02 notes. |
| low | Keep the tolerance and cut a U-shaped slot down the tube so it can stretch | idea | open | 2026-11-06 (approx.) | Only needed if a plain clearance fit fails. | From the design_v02 notes. |
| very low | Find out what test_v05, test_v07 and design_v01 were based on | question | open | 2026-12-16 | Tidies up the history; doesn't affect the design. | "Based on" is "not recorded" for these three. |
