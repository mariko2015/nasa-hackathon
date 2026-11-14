# STATUS

_Last updated: 2026-11-14._

## Where we are

- **Repository contents:** documentation plus the proposed v1 analysis contracts. Documentation covers the ignore rules, working rules, product intent, the challenge statement with its official source PDF, and the rules, timeline and claims policy.
- **Contracts:** proposed v1 JSON Schemas for one analysis request and its result, with one synthetic fixture each, described in [architecture/contracts.md](architecture/contracts.md). They define the site, UTC time, unit, interval, result, missing-state and provenance conventions. No code produces or consumes them yet, and nothing enforces them at runtime.
- **Definitions:** [science/metrics.md](science/metrics.md) defines the conventions, per-instant quantities, summary metrics, events and Earth visibility rules that labels and contract fields map to. [science/reference-numbers.md](science/reference-numbers.md) lists physical sanity numbers for explainer copy and rough test bounds; they are not results. The geometry method document (terrain horizon, ephemeris, disk visibility) is not written yet, although metrics.md refers to its sections 2 and 3.
- **Not present yet:** application code, data pipeline, scientific datasets or kernels, site catalog, frontend, backend services, build tooling and automated tests. No feature of the product can be run from this repository yet.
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
| Relative Markdown links in all repository documents | All targets exist |
| Build and automated tests | Not applicable: no code exists yet |

## Open items

| Item | Needed by | Where |
| --- | --- | --- |
| Read the official submission and judging guides; record the deadline, time zone and demo limits with their source | Before submission | [rules-and-timeline.md](challenge/rules-and-timeline.md) |
| Organizer's answer on pre-event preparation, and the disclosure wording for the project page | Before submission | [rules-and-timeline.md](challenge/rules-and-timeline.md#pre-event-work-disclosure) |
| Check the Resources tab of the official challenge page (not included in the PDF) | Before choosing datasets | [statement.md](challenge/statement.md) |
| Choose a license for the repository | Before publishing the code | [README.md](../README.md#license) |
| Agree the v1 contracts across science and app work, and decide which open gaps go into a later version | Before code depends on them | [contracts.md](architecture/contracts.md#open-gaps-in-v1-proposed-not-decided) |
| Write the geometry method definitions (terrain horizon, ephemeris, disk visibility) that metrics.md refers to | Before the first computation | Not written yet |
| Define `relay_path_visible`, or drop it from a later contract version | Before any relay result | [contracts.md](architecture/contracts.md#definitions) |

## Next steps (plan, nothing below exists yet)

Planned order of capabilities. Each is added, checked and recorded here before the next one starts.

1. Remaining shared conventions: geometry method definitions and the team glossary.
2. Scientific inputs: dataset and kernel manifest with sources and checksums, fetched outside Git.
3. Site catalog and observer geometry.
4. Sun and Earth directions from ephemeris.
5. Terrain horizon from LOLA topography.
6. Sun and Earth visibility against the terrain horizon.
7. Visibility intervals, events, durations and longest gaps.
8. Packaged results with provenance.
9. Application shell, then single-site views, site comparison and date planning.

Optional extensions come only after the baseline (direct sunlight and Earth visibility for the curated sites) works end to end.
