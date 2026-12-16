# CLAUDE.md: standing rules for this project

A 3D-printed grip that holds short Staedtler Noris pencils. Designed in SOLIDWORKS for Makers and printed in PLA on a Bambu Lab A1 mini (0.4 mm nozzle), sliced in Bambu Studio. **This repo is public** on GitHub (`git@github.com:willwilkins/pencil-grip.git`). The GitHub CLI is not installed, so push with plain `git` over SSH.

## Layout
- `tests/test_vNN/`: short test rings. `designs/vNN/`: full prototypes. Always use two-digit numbers.
- Each version folder holds its CAD and print files, a `log.md`, a `photos/` folder and, locally only, a `videos/` folder.
- In `results.csv` and in text, versions are called `test_v01` and `design_v01` (folder `designs/v01`).
- `README.md`: goal, status, current best values, versions waiting to be tested.
- `results.csv`: one row per version. `decisions.md`: dated decisions with reasons. `backlog.md`: ideas, features, to-dos, questions.
- `docs/lessons.md`, `docs/measurements.md`, `logs/sessions/`, `templates/log.md`.

## Version folders
- **Never edit the CAD and print files** (.SLDPRT, .3MF, .gcode.3mf) in a version folder once they are committed. Don't rename, open or re-save them.
- `log.md`, photos and videos can be added to or corrected at any time.
- To build on an older version, copy its folder forward to the next number, and record "Based on" in the new log.md.
- Every new version gets:
  - a `log.md` made from `templates/log.md`
  - a row in `results.csv`
  - a status: designed / printed / tested (or planned, if not modelled yet)
- Keep the README list of untested versions up to date.
- Record each result in that version's own log.md, not in the next version's folder.
- Write "not recorded" where something is missing. Never guess values.
- Print time and filament come from `Metadata/slice_info.config` inside the .gcode.3mf (`prediction` in seconds, `weight` in grams). Reading it is fine (it doesn't change the file):
  `unzip -p <file>.gcode.3mf Metadata/slice_info.config`

## Backlog
- When the user mentions an idea, feature, to-do or question, add it to `backlog.md` with the date added, a status (open / doing / done / dropped) and a priority (top / high / medium / low / very low), with a note saying why it has that priority. Use the user's priority if they give one. Keep the table sorted by priority, and move finished items to the Done table.

## Before every commit
1. **Check for file types not covered by `.gitattributes`.** Binary files must be in LFS. If a new binary type appears (for example .f3d, .gcode, .pdf, .webp), tell the user before adding it. Text types (.md, .csv, .txt) are fine.
   Check what's staged: `git diff --cached --name-only` and `git lfs ls-files`.
2. **Never commit video files.** Videos go in a `videos/` folder inside the version folder (git ignores it). Record each file name in that version's log.md under "Photos and videos", and replace it with a link if the user uploads it later.
3. **Check photos for GPS location data before committing them** (the repo is public). Warn the user if any is found, and don't commit until they decide. For example: `exiftool -gps:all <file>`, or in PowerShell check the photo's Properties > Details.
4. Write commit messages that say what changed and why.

## Writing
- Plain British English.

## Chat summaries
When the user pastes a chat summary:
1. Save it in `logs/sessions/`, named by date (`YYYY-MM-DD_topic.md`, or `YYYY-MM-DD_to_YYYY-MM-DD_topic.md` for a range).
2. Copy the useful facts into the relevant `log.md`, `decisions.md`, `docs/lessons.md`, `docs/measurements.md` and `backlog.md`.
3. Update `README.md` and `results.csv` if status or values change.
