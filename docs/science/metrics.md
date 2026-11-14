# Metric and event definitions (source of truth)

Every UI label and every contract field must map to one row here. If you need a new metric, add it here first.

## Conventions

| Item | Convention |
| --- | --- |
| Angles | degrees |
| Azimuth | clockwise from local north, [0, 360). At the pole: see method.md §2 |
| Elevation | above the local horizontal plane (not above the skyline) |
| Clearance | body center elevation − skyline elevation at the body's azimuth |
| Time | UTC, ISO-8601 with `Z`; durations in seconds |
| Interval | `[start, end)`; samples at start + k·step; the final partial step is weighted by its true duration |
| Coordinates | latitude [−90, 90], longitude °E [0, 360), ME frame, observer height above the DEM surface (m) |

## Per-instant quantities (samples)

| Name | Definition |
| --- | --- |
| `sun_elevation_deg` | Topocentric Sun center elevation |
| `sun_clearance_deg` | Sun center elevation − skyline(az) |
| `sun_visible_disk_fraction` | Visible area fraction of the solar disk, 0–1 (method.md §3) |
| `earth_elevation_deg` | Topocentric Earth center elevation |
| `earth_clearance_deg` | Earth center elevation − skyline(az) |
| `direct_earth_visible` | Boolean under the selected Earth rule and margin |
| `power_potential` *(optional)* | `sun_visible_disk_fraction × max(0, cos θ_inc)` for the selected panel model: `horizontal` → θ = 90° − elev; `vertical_tracking` → θ = elev. Unitless, 0–1. **Not watts.** |

## Summary metrics (over the interval)

| Name | Definition | Note |
| --- | --- | --- |
| `mean_visible_solar_disk_fraction` | Time-weighted mean of the visible fraction | Energy-like |
| `sunlit_time_fraction` | Fraction of time with visible fraction > 0 | "Any sunlight" |
| `longest_dark_interval_seconds` | Longest contiguous span with fraction = 0 | Flag it if truncated by the interval edges |
| `direct_earth_visible_fraction` | Fraction of time `direct_earth_visible` | The rule must be shown |
| `longest_direct_gap_seconds` | Longest contiguous not-visible span | Flag it if truncated |
| `sun_elevation_min/max_deg` | Over the interval | Statement O5 |
| `relay_assisted_visible_fraction` | Fraction of time with direct OR a full relay path | Live contact only |
| `longest_remaining_gap_seconds` | Longest span with neither | |

## Events

Relative to the **landing time T** (= the interval start unless set separately):

| Event | Definition |
| --- | --- |
| `sunset` | First time ≥ T at which the Sun goes from visible fraction > 0 to = 0. If the Sun is hidden at T, `sunset` is the first set after the next rise. In that case also report `sunrise`. |
| `sunrise` | First time ≥ T going from 0 to > 0 |
| `earthset` / `earthrise` | The same, using `direct_earth_visible` |
| Status values | `predicted` (time given), `not_within_interval` (none before end; it does **not** mean "never"), `not_computed`, `unavailable` (data or model can't support it) |
| Countdown | `event_time − cursor_time`, recomputed in the UI as the cursor moves |

## Earth visibility rules

| Rule | Visible when | Use |
| --- | --- | --- |
| `center` + margin (default) | clearance ≥ margin | Headline; the margin is user-adjustable (0–5°) |
| `any_sliver` | clearance > −r⊕ | Matches PGDA; most optimistic |
| `full_disk` | clearance ≥ r⊕ | Most conservative |

The UI must always show which rule is active. Comparisons between scenarios are valid only under identical rules, intervals and steps.

## What these metrics are not

Delivered power, battery state, thermal survival, link margin, data rate, DSN availability. Say so in the UI next to the numbers.
