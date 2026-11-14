# AGENTS.md: start here

Entry point for coding agents and new teammates. Keep it short; detail lives in [docs/](docs/README.md).

## What this repo is

**Lunar Landing Site Navigation**, a team entry for the 2026 NASA Space Apps Challenge "Lunar Landing Site Navigator". The product compares lunar landing sites and dates by showing where the Sun and Earth sit relative to the local terrain horizon, so readers can judge power potential (sunlight) and direct-to-Earth communication windows.

The repo currently contains documentation and proposed data contracts, but no application code. Check [docs/STATUS.md](docs/STATUS.md) for what actually exists before planning work.

## Read in this order

1. [docs/STATUS.md](docs/STATUS.md): current state, open items, next steps. Read it every session.
2. [docs/challenge/statement.md](docs/challenge/statement.md): official requirements with IDs (R, O, C, B).
3. [docs/challenge/rules-and-timeline.md](docs/challenge/rules-and-timeline.md): dates, eligibility, disclosure and the claims policy.
4. [PRODUCT.md](PRODUCT.md): audiences, purpose and design principles.
5. [docs/architecture/contracts.md](docs/architecture/contracts.md): request and result contracts, conventions and missing-state rules.
6. [docs/science/metrics.md](docs/science/metrics.md): exact metric, event and visibility-rule definitions. Read it, and [docs/science/method.md](docs/science/method.md), before any science work; don't improvise definitions.

## How work is done

- **One unit at a time.** Work only on the task you were assigned. A unit is one change that can be explained and checked on its own; split it if it holds two independent capabilities.
- **Before changing files:** state the goal and the requirement IDs it serves, check the dependencies that actually exist, and list the paths you will create or change.
- **Verify** with the checks that apply to what exists. Report the commands you ran and their actual results, including checks you skipped and why. Never call something passing that was not run.
- **Update [docs/STATUS.md](docs/STATUS.md)** when a unit changes what the project can do or what has been checked.
- **Hand off, then stop.** List the changed files and the results, and propose a commit message as plain text describing the actual change. Do not start the next unit without an instruction.
- **Git is manual.** The user stages, commits, pushes and merges. Agents do not run `git add`, `git commit`, amend, push, merge, rebase, or anything that changes the index or history, through any shell, IDE or API. Read-only Git commands (status, diff, log) are fine. Do not touch changes someone else has staged.
- **Commit messages** describe what changed in the repository and why. Do not claim features, tooling or tests that do not exist yet.

## Hard rules

1. **No invented science.** Never write a lunar number (elevation, sunlit share, gap length, coordinate) that was not computed by this project's code or quoted from a cited source. Use `null` or `not_computed` for anything missing. Synthetic data says `fixture` or `synthetic` in the data itself, and is never presented as a result.
2. **Provenance on every result:** dataset filenames, kernel versions, algorithm version and the visibility rules used.
3. **Explicit conventions.** Unless a contract in this repo says otherwise: angles in degrees, azimuth clockwise from local north, times in UTC, intervals `[start, end)`, longitude in °E within [0, 360), Moon Mean Earth/Polar Axis (ME) body-fixed frame. No atmospheric refraction on the Moon.
4. **Claims policy:** follow [rules-and-timeline.md#claims](docs/challenge/rules-and-timeline.md#claims). Results are geometric opportunities under stated assumptions, not delivered power, a working radio link or guaranteed contact.
5. **No large data or secrets in Git.** Terrain rasters and SPICE kernels are fetched by script and checked against pinned checksums; they stay out of the repository (see `.gitignore` and [docs/data/sources.md](docs/data/sources.md)). Commit only small derived files that carry provenance.
6. **Keep credit and licenses intact.** Preserve required attribution, licenses, source dates and scientific provenance for every dataset, kernel and algorithm. Do not claim original authorship of work you did not write.
7. **Baseline first.** Direct sunlight and Earth visibility for the curated sites must work end to end before optional extensions.

## Keeping context fresh

- Any external fact (mission dates, dataset URLs, rules) carries a source and an "as of" date.
- Describe plans as plans. Do not describe a directory, feature or test as working until it exists in this repo and has been checked.
- Docs are written in English. [docs/glossary-id.md](docs/glossary-id.md) is the team's Indonesian glossary; add a term there when you introduce one.
