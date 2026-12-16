# MONICA: simulated vs measured over time

**Site: https://zalf-rpm.github.io/monica_validation/**

How well [MONICA](https://github.com/zalf-rpm/monica) reproduces the
measurements of its test suites, for every commit to `main` and every release:
yields and soil organic carbon of
[muencheberg_v140](https://github.com/zalf-rpm/muencheberg_v140), N and water
leaching of the [microlysimeters](https://github.com/zalf-rpm/microlysimeter).

This repository is written by MONICA's CI, not by hand: the `validate` job
in `.github/workflows/odin.yml` on `main` (MONICA 4, in Odin) and in
`.github/workflows/build.yml` on `monica_cpp_legacy` (MONICA 3, in C++;
until MONICA 4 became `main` this was `master`). For every push to the
branch and every tag it runs the test suites, compares them with the measurements
(`tests/validate.py`, see `tests/README.md` in MONICA) and calls `update.py`
here, which

- stores the run in `runs/<date>-<commit>/`: `validation.json` (the
  statistics) and `report.html` (statistics and plots: simulated time series as
  lines, measurements as dots)
- adds its statistics to `history.json`, which `index.html` shows over time

The releases 3.7.0 to 3.7.4 (the first ones with the Nix flake) were added
afterwards, on 2026-11-12: built from their tags and run with the scenarios
of that day and each release's own monica-parameters, so they are comparable
with the later runs (their messages say so).

`report.html` is a few MB, so it is kept for every release and for the latest
50 runs only; the statistics of all runs stay.

## Two engines

Every run in `history.json` has an `engine`: `cpp` (MONICA 3.x, the C++) or
`odin` (MONICA 4 and later). `index.html` draws one line per engine, so the
C++ bug-fix releases and MONICA 4 are two series that do not join. The CI
passes `--engine`; without it `update.py` takes it from the version (3.x:
`cpp`, 4.x and later: `odin`). The runs from before the field are `cpp`.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The overview page: statistics over time per measured quantity, latest run vs last release, list of runs. Plain HTML/JavaScript, reads `history.json`. |
| `history.json` | Statistics of all runs (overall and per group), commit, engine, date, message, release tags, and the commits of the scenarios and parameters used. |
| `runs/` | One directory per run. |
| `update.py` | Adds a run (called by MONICA's CI). |

## Setup

MONICA's workflow pushes here with a deploy key (write access), whose private
key is the `VALIDATION_DEPLOY_KEY` secret of zalf-rpm/monica. GitHub Pages
serves the `main` branch; `.nojekyll` makes it serve the files as they are.

To try `update.py` locally, with the output directory of `tests/validate.py`:

    python update.py --validation ../monica/validation --commit <sha> \
        --date 2026-11-12T10:00:00Z --message "..." [--tag <tag>] [--engine odin]
