# STATUS

_Last updated: 2026-11-14._

## Where we are

- **Repository contents:** documentation, the proposed v1 analysis contracts, and the pinned scientific-input tooling. Documentation covers the ignore rules, working rules, product intent, the challenge statement with its official source PDF, the rules, timeline and claims policy, the baseline science definitions, a requirement-to-contract map and an Indonesian glossary.
- **Contracts:** proposed v1 JSON Schemas for one analysis request and its result, with one synthetic fixture each, described in [architecture/contracts.md](architecture/contracts.md). They define the site, UTC time, unit, interval, result, missing-state and provenance conventions. No code produces or consumes them yet, and nothing enforces them at runtime.
- **Definitions:** [science/metrics.md](science/metrics.md) defines the conventions, per-instant quantities, summary metrics, events and Earth visibility rules that labels and contract fields map to. [science/reference-numbers.md](science/reference-numbers.md) lists physical sanity numbers for explainer copy and rough test bounds; they are not results. [science/method.md](science/method.md) specifies the baseline geometry: terrain horizon from LOLA, topocentric Sun and Earth directions from SPICE, disk visibility and event refinement. It is a specification only: no code implements it yet.
- **Requirement map and glossary:** [challenge/alignment-2026-10-29.md](challenge/alignment-2026-10-29.md) maps each R, O and C item to the v1 contract, to definitions not yet in v1, or to work outside the contract. [glossary-id.md](glossary-id.md) explains the terms used in these documents in Indonesian.
- **Scientific inputs:** [services/scienceAssets.manifest.json](../services/scienceAssets.manifest.json) pins nine files (seven NAIF SPICE kernels and two PGDA LOLA terrain grids, about 456 MB) by size and SHA-256. [scripts/prepareScienceAssets.py](../scripts/prepareScienceAssets.py) verifies them, or copies them from a teammate's verified folder, under `services/missionScience/data/raw/`, which Git ignores. [data/sources.md](data/sources.md) gives each file's source, citation, role and the facts read from its label. The `ds/` analysis package is set up with its Python 3.12 pin and locked dependencies, and with `ds/pipeline/fetch.py`, which fetches inputs into `ds/data/` (ignored) and pins their digests. No analysis module exists in `ds/` yet.
- **Deferred definitions:** metrics.md and method.md cover the baseline only. Definitions for packaged pipeline output fields and for optional extensions (relay, mast, rover, external research engine) will be added with those components. The validation feed schema belongs with the app's feed loader and is not part of these contracts.
- **Not present yet:** analysis code (geometry, horizon, visibility, events), the site catalog, frontend, backend services, build tooling and automated tests. No feature of the product can be run from this repository yet.
- **Scientific results:** none. No lunar number has been computed in this repository. The fixtures are synthetic (`data_state: "fixture"`, all metrics `null`).

## Checks on the current contents (2026-11-14)

| Check | Result |
| --- | --- |
| SHA-256 of [the source PDF](sources/challenge-statement-2026.pdf) against the digest quoted in [statement.md](challenge/statement.md) | Match (`9e23c63c…e7be2f`) |
| [statement.md](challenge/statement.md) read against the PDF text (ask, objectives, considerations, background) | Consistent; the closing "own additions" section is the team's note, not NASA text |
| Both contract schemas checked as valid JSON Schema draft 2020-12 (Python `jsonschema` 4.26.0) | Pass |
| Request and result fixtures validated against their schemas | Pass, 2 of 2 |
| Hand-made invalid variants (out-of-range coordinates and fractions, non-`Z` times, zero or fractional step, unknown fields and enum values, `predicted` event without a time, non-predicted event with a time, missing required fields) | All 17 rejected |
| Valid variants (`predicted` event with time, `not_within_interval` with nulls, all-`null` sample) | All 3 accepted |
| Known schema limits confirmed: `end_utc` before `start_utc` and `computed` results without provenance are accepted; calendar validity of times is checked only with format checking enabled | As documented in [contracts.md](architecture/contracts.md#what-the-v1-schemas-do-not-check) |
| Derived values in [reference-numbers.md](science/reference-numbers.md) recomputed from their stated formulas (R = 1737.4 km, mean Earth–Moon distance 384,400 km) | 12 of 12 agree to the stated rounding. The 6 standard astronomical values (axis tilt, month lengths, eclipse year, libration amplitudes) are quoted, not recomputed |
| Every result-contract field mapped to a definition in [metrics.md](science/metrics.md) | 13 of 17 have a row. `time_utc`, `sun_azimuth_deg` and `earth_azimuth_deg` are covered only by the conventions table; `relay_path_visible` has no definition. See [contracts.md](architecture/contracts.md#definitions) |
| Internal consistency of [method.md](science/method.md) formulas and figures: disk fraction gives 0, 0.5 and 1 at clearance −r, 0 and +r; Sun radius 0.2666° and Earth radius 0.90–1.00° match the reference diameters; a 0.4 m height error gives 0.23° at 100 m and 0.02° at 1 km; a 300 m offset tilts local vertical by about 0.01°; rays from 80°S leave the 80°S mosaic within 200 km | All consistent (arithmetic checks only, no data run) |
| Every v1 field named in [alignment-2026-10-29.md](challenge/alignment-2026-10-29.md) exists in the schemas, and every "not in v1" item is absent from them | Pass |
| Relative Markdown links in all repository documents | All targets exist |
| External links in [method.md](science/method.md) (PGDA products 69 and 90, NAIF kernels, JPL Horizons, the product 90 DOI, NTRS) | All 6 return HTTP 200; page contents were not re-read |
| All nine pinned assets downloaded from their NAIF and PGDA URLs (2026-11-14, about 4.6 minutes) and checked with `prepareScienceAssets.py` | `Verified 9 pinned scientific assets`, under Python 3.12 and 3.11; remote sizes matched the manifest before download |
| `prepareScienceAssets.py` failure paths, on a reduced manifest in a temporary folder: missing file without a source, same-size tampered file, wrong-size and wrong-content source, path escaping the root | All rejected; a verified source copies and re-verifies; no partial file is left behind |
| `ds/` environment: `uv sync --locked --python 3.12` (uv 0.13.8) | 18 packages installed from the lock (numpy 2.5.4, astropy 8.0.2, rasterio 1.5.2, spiceypy 8.3.0, pytest 9.2.0); `ds/uv.lock` unchanged |
| `ds/pipeline/fetch.py` with the verified kernels placed in `ds/data/` | The five Moon kernels pinned with the same SHA-256 as the manifest; a modified kernel is rejected |
| SPICE kernels loaded with `spiceypy` | `MOON_ME_DE440_ME421` (31009) defined with `MOON_ME` as an identity alias; PA–ME rotation 0.0289° (about 875 m); kernel coverage spans 2026. See [data/sources.md](data/sources.md#geometry-nasa-jpl-naif-spice) |
| LOLA grid labels read with `rasterio` | Polar stereographic on a 1737.4 km sphere, float32 metres, NaN fill, edges at 80.0°S and 60.0°S; no body-fixed frame named in the files. The two grids differ by 1.3–25.2 m at four shared points |
| External links in [data/sources.md](data/sources.md) (NAIF kernel files and archive, PGDA files and product pages, DOI, NTRS, NASA, SVS, Moon Trek, Horizons) | All 20 return HTTP 200; page contents were not re-read |
| Automated tests | None yet: no analysis module exists |

## Open items

| Item | Needed by | Where |
| --- | --- | --- |
| Read the official submission and judging guides; record the deadline, time zone and demo limits with their source | Before submission | [rules-and-timeline.md](challenge/rules-and-timeline.md) |
| Organizer's answer on pre-event preparation, and the disclosure wording for the project page | Before submission | [rules-and-timeline.md](challenge/rules-and-timeline.md#pre-event-work-disclosure) |
| Check the Resources tab of the official challenge page (not included in the PDF) | Before choosing datasets | [statement.md](challenge/statement.md) |
| Choose a license for the repository | Before publishing the code | [README.md](../README.md#license) |
| Agree the v1 contracts across science and app work, and decide which open gaps go into a later version | Before code depends on them | [contracts.md](architecture/contracts.md#open-gaps-in-v1-proposed-not-decided) |
| The LOLA files do not name their body-fixed frame; the MOON_ME (DE421) frame rests on the product 90 page. Re-read that page, and check the product 69 definitions when those maps are acquired | Before validation against PGDA maps | [data/sources.md](data/sources.md#terrain-nasa-goddard-pgda-lola) |
| Confirm which Moon body-fixed frame JPL Horizons uses for `coord@301` before the ephemeris cross-check | Before the ephemeris check | [method.md](science/method.md#2-ephemeris-spice) |
| Define `relay_path_visible`, or drop it from a later contract version | Before any relay result | [contracts.md](architecture/contracts.md#definitions) |

## Next steps (plan, nothing below exists yet)

Planned order of capabilities. Each is added, checked and recorded here before the next one starts.

1. Site catalog and observer geometry.
2. Sun and Earth directions from ephemeris.
3. Terrain horizon from LOLA topography.
4. Sun and Earth visibility against the terrain horizon.
5. Visibility intervals, events, durations and longest gaps.
6. Packaged results with provenance.
7. Application shell, then single-site views, site comparison and date planning.

Optional extensions come only after the baseline (direct sunlight and Earth visibility for the curated sites) works end to end.
