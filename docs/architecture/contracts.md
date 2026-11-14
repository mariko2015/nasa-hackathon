# Data contracts

Status: **proposed v1**. No code in this repository produces or consumes these contracts yet. They fix the shape and conventions that the first analysis code and the app must agree on.

| File | What it is |
| --- | --- |
| [contracts/clps-request.schema.json](../../contracts/clps-request.schema.json) | Analysis request: one site, one time interval, the Earth margin and the relay scenario |
| [contracts/clps-ds-result.schema.json](../../contracts/clps-ds-result.schema.json) | Analysis result for that request: skyline, samples, summary, events, provenance, warnings |
| [examples/clps-request.fixture.json](../../examples/clps-request.fixture.json) | Synthetic request fixture |
| [examples/clps-ds-result.fixture.json](../../examples/clps-ds-result.fixture.json) | Synthetic result fixture (`data_state: "fixture"`, nothing computed) |

Both schemas use JSON Schema draft 2020-12. The `clps-` prefix in the file names and in `schema_version` (`clps-analysis-v1`, `clps-result-v1`) is a stable contract identifier. It refers to the NASA Commercial Lunar Payload Services context of the challenge and is not the project name. Renaming it would require a new schema version.

## Conventions

| Item | Contract rule | Where it is enforced |
| --- | --- | --- |
| Angles | Degrees. Azimuth in [0, 360), elevation in [−90, 90] | Schema ranges |
| Azimuth reference | Clockwise from local north | Stated in `conventions.azimuth`; the schema accepts any non-empty string |
| Elevation | Above the local horizontal plane, not above the skyline | Documentation only |
| Time | UTC, ISO 8601 date-time ending in `Z` | `pattern: "Z$"` on request, sample and predicted event times; `format: date-time` only when format checking is enabled |
| Durations | Seconds | Field names end in `_seconds`; `conventions.duration_unit` |
| Interval | `[start_utc, end_utc)`: start included, end excluded; `step_seconds` is a positive integer | Integer and minimum in schema; ordering of start and end is not checked |
| Site | `latitude_deg` in [−90, 90], `longitude_deg_east` in [0, 360), `observer_height_m` ≥ 0 | Schema ranges |
| Body-fixed frame | Must be named explicitly in `site.body_fixed_frame`; the intended frame is the Moon Mean Earth/Polar Axis (ME) frame | Schema requires a non-empty string only |
| Observer height reference | Named in `conventions.observer_height_reference` (height above the terrain surface) | Free string |

## Request (`clps-analysis-v1`)

The body sits under `input`, with an optional `run_ml` flag (default `false`) beside it. Unknown properties are rejected at every level.

| Field | Meaning |
| --- | --- |
| `input.schema_version` | `"clps-analysis-v1"` |
| `input.site` | `id`, `latitude_deg`, `longitude_deg_east`, `observer_height_m`, `body_fixed_frame` |
| `input.time` | `start_utc`, `end_utc`, `step_seconds` |
| `input.earth_elevation_margin_deg` | Margin in [0, 90] degrees that Earth's center must clear above the skyline |
| `input.relay_scenario_id` | `direct_only` for the baseline. Other values (`one_relay`, `two_relays`, `mother_children`, `rim_node_relay`) are reserved for an optional extension |

## Result (`clps-result-v1`)

All fields below are required. Unknown properties are rejected everywhere except inside `conventions`, which accepts extra keys.

| Field | Meaning |
| --- | --- |
| `data_state` | `computed` (produced by an analysis run), `fixture` (synthetic, for contract work only) or `unavailable` (the data or model cannot support the request) |
| `analysis_id` | Identifier of the run or fixture |
| `site`, `time` | Echo of the request, with the same rules |
| `conventions` | `azimuth`, `angle_unit`, `time_scale`, `duration_unit`, `interval`, `observer_height_reference`, `sun_visibility_rule`, `earth_visibility_rule`, as explicit strings |
| `skyline[]` | `{azimuth_deg, elevation_deg}`: terrain horizon elevation per azimuth |
| `samples[]` | Per instant: `time_utc`, Sun and Earth azimuth and elevation, `sun_visible_disk_fraction` (0–1), `direct_earth_visible`, `relay_path_visible` |
| `summary` | `mean_visible_solar_disk_fraction`, `sunlit_time_fraction`, `longest_dark_interval_seconds`, `direct_earth_visible_fraction`, `longest_direct_gap_seconds`, `relay_assisted_visible_fraction`, `longest_remaining_gap_seconds` |
| `events.sunset`, `events.earthset` | `{status, time_utc, seconds_from_start}` |
| `relay` | `scenario_id`, `configuration_id` |
| `provenance` | `algorithm_version` and `datasets[]` of `{filename, version_or_sha256, source_url}` |
| `warnings[]` | Plain-language limits of this result |

## Definitions

Sample, summary and event fields take their meaning from [science/metrics.md](../science/metrics.md). That file is the source of truth for labels; change a definition there before changing a schema. How the values are to be computed is specified in [science/method.md](../science/method.md). Exceptions and differences in the current result fields:

- `time_utc`, `sun_azimuth_deg` and `earth_azimuth_deg` follow the time and azimuth rows of its conventions table and have no row of their own.
- `relay_path_visible` (per sample) has no definition yet. It must stay `null` until one is written.
- metrics.md also defines quantities the v1 schema does not carry yet (`sun_clearance_deg`, `earth_clearance_deg`, `power_potential`, `sunrise`, `earthrise`, minimum and maximum Sun elevation); they match the open gaps listed below.

## Missing state

- **`null` means not computed. It never means zero.** Every sample and summary quantity accepts `null`; consumers must show it as "not computed", not as 0 or false.
- An empty `skyline` or `samples` array means nothing was computed for that part.
- Event `status` values:
  - `predicted`: the event happens within the interval. `time_utc` (ending in `Z`) and `seconds_from_start` (≥ 0, from `time.start_utc`) are required.
  - `not_within_interval`: no such event before `end_utc`. This does not mean it never happens.
  - `not_computed`: the analysis did not evaluate it.
  - `unavailable`: the data or model cannot support it.

  For every status except `predicted`, `time_utc` and `seconds_from_start` must be `null`. The schema enforces this pairing.
- A fixture is never a result. It carries `data_state: "fixture"`, `null` metrics, `not_computed` events and warnings that say so. Placeholder strings such as `TEAM_MUST_SPECIFY_FRAME` in the fixtures are deliberate: they mark values the contract still requires a computed result to state.

## Provenance

A `computed` result must name its `algorithm_version` and every dataset or kernel it used, with filename, version or SHA-256, and source URL. The v1 schema allows `algorithm_version: null` and an empty `datasets` list so that fixtures validate. Checking that a computed result fills them is a consumer or producer rule, not a schema rule (see below).

## What the v1 schemas do not check

These rules must be enforced by the code that produces or reads results:

- Calendar validity of timestamps. `format: date-time` is an annotation in draft 2020-12: a validator rejects a value such as `2026-13-45T99:00:00Z` only when format checking is turned on (in Python `jsonschema`, pass `format_checker=FormatChecker()`). The `Z$` pattern is always enforced.
- `end_utc` is after `start_utc`, and sample times fall inside `[start_utc, end_utc)` on the step grid.
- `data_state: "computed"` comes with a non-null `algorithm_version`, at least one dataset, and computed values.
- The frame string names a real frame, and `conventions` values match the conventions above (they are free strings).
- Event `time_utc` and `seconds_from_start` agree with each other.
- Comparisons between results are valid only under identical visibility rules, margins, intervals and steps.

## Open gaps in v1 (proposed, not decided)

The v1 shape does not yet cover several statement objectives. Candidate additions for a later version, to be agreed before any code depends on them:

| Gap | Candidate change | Statement IDs |
| --- | --- | --- |
| Countdowns relative to a landing time | Optional `input.landing_time_utc`, defaulting to `start_utc` | O4, C6 |
| Earth rule not selectable in the request | `input.earth_visibility_rule`: `center`, `any_sliver`, `full_disk` | O5 |
| Clearance above the skyline not reported | `sun_clearance_deg`, `earth_clearance_deg` per sample | R2 |
| No "next window" after a set | `events.sunrise`, `events.earthrise` with the same shape | O4 |
| Elevation range and truncated gaps | `sun_elevation_min_deg`, `sun_elevation_max_deg`, truncation flags on longest gaps | O5, C4 |
| Visibility windows as lists | `windows.sun[]`, `windows.earth[]` of `{start_utc, end_utc}` | O5, O7 |
| Curated site metadata | `site.name`, `category`, `source` | O1 |
| Frame left open | Fix `body_fixed_frame` to the Moon ME frame | C2 |
| Skyline reproducibility | Azimuth step, maximum range and terrain files in `provenance` | C2, C9 |

Any such change gets a new `schema_version` and a matching fixture in `examples/`.

## Validating

The fixtures must validate against their schemas. With Python and `jsonschema` 4 or later, from the repository root:

```bash
python -c "import json,jsonschema as j; r=lambda p: json.load(open(p,encoding='utf-8')); [j.validate(r(i), r(s)) for i,s in [('examples/clps-request.fixture.json','contracts/clps-request.schema.json'),('examples/clps-ds-result.fixture.json','contracts/clps-ds-result.schema.json')]]; print('ok')"
```

Recorded results are in [docs/STATUS.md](../STATUS.md).
