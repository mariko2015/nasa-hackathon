# Alignment: challenge requirements and the data contracts

The date in the file name is when the team first drafted this requirement-to-contract map (2026-10-29). This version was rewritten on 2026-11-14 against the contracts actually in this repository; older wording is not carried over.

Source: the official statement PDF, [sources/challenge-statement-2026.pdf](../sources/challenge-statement-2026.pdf) (6 pages, SHA-256 `9e23c63c…e7be2f`), condensed with requirement IDs in [statement.md](statement.md). The Resources tab of the challenge page is not part of the PDF and has not been reviewed here.

Most objectives in the statement use optional wording ("you may consider"). The map below is the team's delivery view, not an official checklist.

## How to read the map

- **v1 contract:** carried by [clps-request.schema.json](../../contracts/clps-request.schema.json) or [clps-ds-result.schema.json](../../contracts/clps-ds-result.schema.json) today.
- **Defined, not in v1:** defined in [metrics.md](../science/metrics.md) but missing from the v1 schema; listed as an open gap in [contracts.md](../architecture/contracts.md#open-gaps-in-v1-proposed-not-decided).
- **Outside the contract:** belongs to the app, the method or the data, not to the result shape.

Nothing in this map is implemented yet: no code produces or reads these contracts.

## Core requirements

| ID | Requirement | v1 contract | Defined, not in v1 | Outside the contract |
| --- | --- | --- | --- | --- |
| R1 | Compare sites and dates quickly | One result per site and interval; `conventions` records the rules a comparison must match | — | Comparing several results, and checking that rules, intervals and steps are identical (metrics.md) |
| R2 | Sun and Earth relative to the horizon | `skyline[]`; per-sample Sun and Earth azimuth and elevation | `sun_clearance_deg`, `earth_clearance_deg` | Charts |
| R3 | Power generation potential | `sun_visible_disk_fraction`; `mean_visible_solar_disk_fraction`, `sunlit_time_fraction`, `longest_dark_interval_seconds` | `power_potential` (unitless proxy, not watts) | Panel models |
| R4 | Direct-to-Earth windows | `direct_earth_visible`; `direct_earth_visible_fraction`, `longest_direct_gap_seconds`; `events.earthset`; `earth_elevation_margin_deg` in the request | Selectable Earth rule in the request; window lists | Radio link performance (not modelled) |
| R5 | Intuitive for planners, educators and the public | Explicit units and rules in `conventions`; `data_state`; `null` as not computed; `warnings[]` | — | Plain-language explanation and accessible controls ([PRODUCT.md](../../PRODUCT.md)) |

## Objectives

| ID | Objective | v1 contract | Defined, not in v1 | Outside the contract |
| --- | --- | --- | --- | --- |
| O1 | Curated sites and custom coordinates | `site.id`, `latitude_deg`, `longitude_deg_east`, `observer_height_m`, `body_fixed_frame` | Site name, category and source | The curated catalog itself |
| O2 | Side-by-side or sequential comparison | One site per request | — | Running and laying out several requests |
| O3 | Date and time selection; change across lunar days and seasons | `time.start_utc`, `end_utc`, `step_seconds` | Landing time separate from the interval start | Date controls |
| O4 | Time remaining before sunset or Earthset | `events.sunset`, `events.earthset` with `status`, `time_utc`, `seconds_from_start` | `sunrise`, `earthrise` | Countdown from the timeline cursor, recomputed from the event time |
| O5 | Solar elevation, sunlight duration, Earth visibility windows | `sun_elevation_deg` per sample; `sunlit_time_fraction`; `direct_earth_visible_fraction` | `sun_elevation_min_deg`, `sun_elevation_max_deg`; truncation flags; window lists | — |
| O6 | 2D, 3D or other visualizations | — | — | App |
| O7 | Timelines or animations | Ordered `samples[]` on a fixed step | — | App |
| O8 | Detail for planners, explanation for others | `warnings[]`, `conventions` | — | App copy and layout |

## Technical considerations

| ID | Consideration | Where it is handled |
| --- | --- | --- |
| C1 | Ephemeris from JPL Horizons or precomputed data | Method §2 (SPICE, cross-checked against Horizons); kernels named in `provenance.datasets[]` |
| C2 | LOLA topography | Method §1; DEM files named in `provenance.datasets[]` |
| C3 | No atmosphere, no refraction | Method: no refraction correction; horizon from terrain and curvature |
| C4 | Solar elevation shown prominently | `sun_elevation_deg` per sample |
| C5 | Rapid comparison of many site–date combinations | Small per-scenario results; how many can be served quickly is not designed yet |
| C6 | Time to sunset or Earthset communicated clearly | `events.*`; event semantics in metrics.md |
| C9 | Actual topography changes horizons and windows | `skyline[]` from LOLA terrain (method §1) |
| C10 | Earth libration and orbital variation | Topocentric SPICE vectors per sample (method §2); no fixed Earth position is assumed |
| C11 | Steep south-pole terrain and deep shadow | Method §1: near-field resolution and far-field range; near-horizon error range (method §5) |

C7, C8 and C12 (lunar versus terrestrial contrast, why small changes matter, response to schedule slips) are product and explanation goals, not contract fields.

## Contract rules still to settle

These follow from the definitions in [metrics.md](../science/metrics.md) and the limits listed in [contracts.md](../architecture/contracts.md#what-the-v1-schemas-do-not-check):

1. **Frame and height reference.** The fixtures leave the frame and the observer height reference as placeholders on purpose. A computed result must name the Moon ME frame and state that the height is above the DEM surface.
2. **Interval and workload.** The producer must reject intervals that end before they start and must cap the number of samples. The final partial step is weighted by its true duration.
3. **Samples versus summary.** Samples describe instants; summary metrics describe the whole interval. `null` means not computed, never zero.
4. **Events.** `sunset` and `earthset` are the next visible-to-hidden transition at or after the landing time (in v1, the interval start) under the selected rule. If the body is hidden at that time, the initial hidden state is not a set event; the next set after the next rise is reported. With no transition before `end_utc`, report `not_within_interval`, which does not mean the body never sets.
5. **Comparability.** Two results are comparable only under identical visibility rules, margins, intervals and steps. A site or period outside the supported data coverage returns `unavailable`.
6. **Claims.** Results are geometric opportunities, not delivered power, thermal survival or a radio link ([claims policy](rules-and-timeline.md#claims)).
7. **Relay fields.** Relay scenarios other than `direct_only`, `relay_path_visible` and the relay summary fields belong to an optional extension. The baseline sends `direct_only`; `relay_path_visible` has no definition yet and stays `null`; the relay summary fields carry meaning only once a relay scenario is defined.
