# pencil-grip

A 3D-printed grip that holds short Staedtler Noris pencils.

- **CAD:** SOLIDWORKS for Makers (parametric, using global variables)
- **Printer:** Bambu Lab A1 mini, 0.4 mm nozzle, PLA
- **Slicer:** Bambu Studio

CAD and print files are stored with [Git LFS](https://git-lfs.com/). Install it before cloning so you get the real files rather than pointers.

## Current status (18 Dec 2026)
- Seven test rings (test_v01 to test_v07) and two full prototypes (design_v01, design_v02) have been made. **No version fits well yet.**
- design_v01 was too tight over its length: the pencil only went in a few cm, with force.
- design_v02 (a tube with a stopper and a slotted, two-prong top) strung so badly that the pencil couldn't go in. After trimming (18 Dec), a pencil fits, but it splays the two prongs apart. The two-prong design is not being taken forward; the next design will be a plain cylinder.
- Calipers (18 Dec): the printed prototype bores are 7.08 mm (design_v01) and about 7.24 mm (design_v02), against 7.48 mm in the model. Both are smaller than the 7.5 mm pencil.
- design_v03 (thinner walls, to cut print time, and a plain cylindrical bore) is planned but not modelled.
- Measuring the exported models (16 Dec) showed that test_v01 to test_v04 all had the same 7.35 mm bore. Their bore wasn't linked to the equations, so the fit changes never reached the model. The bores actually tried so far are 7.35, 7.75 (test_v05), 7.55 (test_v06) and 7.50 mm (test_v07); the prototypes are 7.48 mm. All bores are round.
- Open question: test_v05 (a 7.75 mm bore in the model and G-code) came out "0.8-0.9 mm too large". The cause isn't in the files; the printed ring needs measuring. See [backlog.md](backlog.md).

## Next steps (18 Dec 2026)
Details and reasons are in [backlog.md](backlog.md). Test prints and their results are in [print_calibration/log.md](print_calibration/log.md).

**Do this first:** clear the filament jam in the printer. Neither the filament nor the PTFE tube will pull out, so nothing can be printed ([details](print_calibration/log.md)).

1. **Ladder print:** finish modelling it in SOLIDWORKS (a row of round holes around 7.0-8.0 mm), print it with the grip's settings, and measure each hole with the calipers. This gives the printed-vs-designed difference and the bore to use.
2. **All-in-one test print (baseline):** re-select the "Generic PLA @BBL A1M" filament profile and re-slice, keeping the designer's other settings. Print at 220 C and record the results, especially stringing and tolerance.
3. **If it strings:** print a temperature tower (for example 230 down to 190 C) and pick the lowest temperature that still prints well. Change one thing at a time. The corrected tower slice is ready (the first one was 230 C throughout).
4. **Then:** make an Elegoo translucent PLA filament profile (based on Generic PLA, 190-230 C) and give it that temperature. If stringing is still there, dry the spool next.
5. **design_v03:** a plain cylindrical bore, sized from the ladder results.

## Current best values

| Value | Current best | Confidence |
|---|---|---|
| Pencil (across corners) | 7.5 mm | Two pencils measured 7.44 to 7.48 mm across corners (18 Dec), mean 7.46 mm. Across flats 6.90 and 6.92 mm; the corners are rounded |
| Bore equation | pencil + clearance + hole_comp | Settled |
| Bore (model) | not settled: between 7.35 and 7.75 mm | 7.35 was too tight and 7.75 too loose; the results for 7.55 (test_v06) and 7.50 (test_v07) are not recorded |
| Clearance | not settled | Only test_v05 (0.1 mm) to v07 (0 mm) really used it |
| hole_comp | 0.15 mm in test_v05, 0 in test_v06 and v07 | Printed holes are about 0.1-0.2 mm undersize (planning chat), but the prototypes measured 0.24 mm (design_v02) and 0.40 mm (design_v01) undersize |
| Line width | 0.42 mm | Settled |
| Walls | 4 (1.68 mm) | design_v03 plans thinner walls |
| Fit to aim for | Light push, pencil can be removed | Settled |

## Waiting to be tested

| Version | What's needed |
|---|---|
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
print_calibration/ printer test prints: what was done, why, and results
```

Each version folder holds:
- the SOLIDWORKS part (`.SLDPRT`)
- the exported `.3MF`
- the sliced Bambu Studio project (`.gcode.3mf`), where one was saved
- a `log.md`
- a `photos/` folder

Print time and filament weight in `results.csv` are Bambu Studio's estimates.

The 5-6 Nov 2026 commit dates were reconstructed from file modification times on 16 Dec 2026.
