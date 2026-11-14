# Lunar Landing Site Navigation

A tool for comparing lunar landing sites and dates by where the Sun and Earth sit relative to each site's terrain horizon. It answers the 2026 NASA Space Apps Challenge **Lunar Landing Site Navigator** ([statement](docs/challenge/statement.md)).

The aim is to help mission planners, educators and the public judge two things quickly for any site and date:

- **Power potential:** when, and how high, the Sun is above the local terrain horizon.
- **Direct-to-Earth communication windows:** when Earth is above that horizon.

Results will be reported as geometric opportunities under stated assumptions, not as delivered power or a guaranteed radio link (see the [claims policy](docs/challenge/rules-and-timeline.md#claims)).

## Current state

This repository currently holds documentation and the proposed v1 analysis contracts: the challenge statement and its source PDF, the rules and claims policy, product intent, working conventions, and JSON Schemas for an analysis request and result with synthetic fixtures ([contracts](docs/architecture/contracts.md)). It also holds the pinned scientific-input manifest and its verifier, and the `ds/` analysis package setup. There is no analysis or application code, and no automated test yet. See [docs/STATUS.md](docs/STATUS.md) for the checked state and what comes next.

## Start here

1. [docs/STATUS.md](docs/STATUS.md): current state, open items, next steps.
2. [docs/challenge/statement.md](docs/challenge/statement.md): the official requirements with IDs (R, O, C, B).
3. [docs/challenge/rules-and-timeline.md](docs/challenge/rules-and-timeline.md): dates, eligibility, disclosure and claims.
4. [PRODUCT.md](PRODUCT.md): who the product is for and the principles it follows.
5. [AGENTS.md](AGENTS.md): working rules for teammates and coding agents.

Full documentation index: [docs/README.md](docs/README.md).

## Sources

The challenge statement PDF in [docs/sources/](docs/sources/) is the official NASA Space Apps Challenge 2026 text, kept unmodified. Scientific inputs (NAIF SPICE kernels and NASA PGDA LOLA terrain) are not stored in Git. They are pinned by size and SHA-256 in [services/scienceAssets.manifest.json](services/scienceAssets.manifest.json), fetched by script, and verified with `python scripts/prepareScienceAssets.py`. Sources, citations and download commands are in [docs/data/sources.md](docs/data/sources.md).

## License

No license has been chosen for this repository yet. See the open items in [docs/STATUS.md](docs/STATUS.md).
