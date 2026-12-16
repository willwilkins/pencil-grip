# pencil-grip

A 3D-printed grip that holds short Staedtler Noris pencils.

- **CAD:** SOLIDWORKS for Makers (parametric, using global variables)
- **Printer:** Bambu Lab A1 mini, 0.4 mm nozzle, PLA
- **Slicer:** Bambu Studio

CAD and print files are stored with [Git LFS](https://git-lfs.com/). Install it before cloning so you get the real files rather than pointers.

## Current status (16 Dec 2026)
- Seven test rings (test_v01 to test_v07) and two full prototypes (design_v01, design_v02) have been made. **No version fits well yet.**
- design_v01 was too tight over its length: the pencil only went in a few cm, with force.
- design_v02 (a tube with a stopper 40 mm in) strung so badly that the pencil couldn't go in. It will be trimmed and retested.
- design_v03 (thinner walls, to cut print time) is planned but not modelled.
- Measuring the exported models (16 Dec) showed that test_v01 to test_v04 all had the same 7.35 mm bore. Their bore wasn't linked to the equations, so the fit changes never reached the model. The bores actually tried so far are 7.35, 7.75 (test_v05), 7.55 (test_v06) and 7.50 mm (test_v07); the prototypes are 7.48 mm. All bores are round.
- Open question: test_v05 (a 7.75 mm bore in the model and G-code) came out "0.8-0.9 mm too large". The cause isn't in the files; the printed ring needs measuring. See [backlog.md](backlog.md).

## Current best values

| Value | Current best | Confidence |
|---|---|---|
| Pencil (across corners) | 7.5 mm | Re-measured at 7.46, 7.52 and 7.54 mm; calipers still to be used |
| Bore equation | pencil + clearance + hole_comp | Settled |
| Bore (model) | not settled: between 7.35 and 7.75 mm | 7.35 was too tight and 7.75 too loose; the results for 7.55 (test_v06) and 7.50 (test_v07) are not recorded |
| Clearance | not settled | Only test_v05 (0.1 mm) to v07 (0 mm) really used it |
| hole_comp | 0.15 mm in test_v05, 0 in test_v06 and v07 | Printed holes are about 0.1-0.2 mm undersize |
| Line width | 0.42 mm | Settled |
| Walls | 4 (1.68 mm) | design_v03 plans thinner walls |
| Fit to aim for | Light push, pencil can be removed | Settled |

## Waiting to be tested

| Version | What's needed |
|---|---|
| design_v02 | Trim the strings, photograph, retest the fit |
| test_v06 | Printed; result not recorded |
| test_v07 | Printed; result not recorded |
| test_v04 | Sliced; not recorded whether it was printed or what happened |
| design_v03 | Not modelled yet (thinner walls) |

## Repo layout

```
README.md          this file
CLAUDE.md          standing rules for working on the project
results.csv        one row per version: settings, print time, filament, result
decisions.md       dated design decisions with reasons
backlog.md         ideas, features, to-dos and open questions
docs/              lessons.md, measurements.md
logs/sessions/     summaries of planning chats
templates/log.md   template for each version's log
tests/test_vNN/    short test rings
designs/vNN/       full prototypes
```

Each version folder holds:
- the SOLIDWORKS part (`.SLDPRT`)
- the exported `.3MF`
- the sliced Bambu Studio project (`.gcode.3mf`), where one was saved
- a `log.md`
- a `photos/` folder

Print time and filament weight in `results.csv` are Bambu Studio's estimates.

The 5-6 Nov 2026 commit dates were reconstructed from file modification times on 16 Dec 2026.
