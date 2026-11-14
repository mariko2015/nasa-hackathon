# Geometry method

Status: **proposed specification**. This is the baseline method for computing the results defined in [metrics.md](metrics.md) and carried by the [analysis contracts](../architecture/contracts.md). Change it here first, then in code.

**Not implemented yet.** No code in this repository runs this method. The pinned inputs it relies on (the 80 m and 240 m LOLA grids and the SPICE kernels) can be fetched and checksum-verified outside Git, and their labels have been read; see [data/sources.md](../data/sources.md). The 20 m, 30 m and 60 m grids, the height-error layers and the PGDA validation maps are not acquired. Facts quoted from provider pages carry the date they were read. Until a step has code, tests and recorded results, treat it as a requirement, not as a capability.

## Pipeline overview

```
site (lat, lon °E, ME frame, observer height h)
   │
   ├─► 1. Terrain horizon (skyline) ── LOLA DEMs (20/80 m near, 240 m far)
   │        elevation_deg[az] for az in 0..360 step Δaz
   │
   ├─► 2. Ephemeris ── SPICE (DE440s + moon_pa + frames kernel)
   │        Sun and Earth az/el (topocentric) every Δt over [start, end)
   │
   ├─► 3. Visibility ── compare body elevation to skyline(az), with disk size
   │        sun_visible_fraction(t), earth_visible(t) by rule
   │
   ├─► 4. Events ── transitions, refined by bisection
   │
   └─► 5. Metrics + provenance ── JSON per (site, interval)
```

The Moon has no atmosphere, so no refraction correction is applied anywhere: the horizon is set by the local terrain and the curvature of the lunar sphere (statement C3).

## 1. Terrain horizon

- **Source:** NASA Goddard PGDA, LOLA south-pole products, [PGDA product 90](https://pgda.gsfc.nasa.gov/products/90). Citation: Barker et al. 2023, "A New View of the Lunar South Pole from LOLA", *Planet. Sci. J.* 4, 183, [doi:10.3847/PSJ/acf3e1](https://doi.org/10.3847/PSJ/acf3e1).
- **Frame and heights:** the product 90 page (read 2026-11-02) describes the grids as south polar stereographic X/Y metres in the **MOON_ME frame of the JPL DE421 ephemeris**. The labels of the two pinned grids (read 2026-11-14) state a polar stereographic projection on a **1737.4 km sphere**, with heights in metres relative to it, but do not name a body-fixed frame; the frame rests on the product page. Check the label of every further grid before use.
- **Observer:** surface height from the DEM at the site, plus the observer height `h` (default 2 m, exposed as an assumption).
- **Rays:** for each azimuth (default **1440**, i.e. 0.25°), march outward along the surface. At distance `d`, the terrain point's elevation angle is

  `elev = atan2( (z_t − z_o) − d²/(2R), d )`  (small-angle form)

  For better accuracy, use exact 3D vectors in body-fixed Cartesian coordinates: angle = asin( (P_t − P_o) · û_up / |P_t − P_o| ). Take the **maximum** over the ray.
- **Extent and resolution:** 20 m (windowed read) out to ~10–20 km, 80 m out to ~100 km, and 240 m out to **150–200 km** (see [reference-numbers.md](reference-numbers.md) for why far terrain matters). Rays from sites near 80°S leave the 80°S mosaic before 200 km, so the 60°S mosaic must be stitched in for the far field. A 30 m 75°S grid can replace the 80 m grid in the mid-field; a 60 m 60°S grid covers sites near 70°S throughout.
- **Sampling along the ray:** step ≈ the DEM pixel size near the observer, growing with distance (e.g. a step proportional to d/200). Use bilinear interpolation.
- **Output:** `skyline[az] = max elevation (deg)`. Cache it per site. It is time-independent.

## 2. Ephemeris (SPICE)

Kernels (pinned and verified; see [data/sources.md](../data/sources.md#geometry-nasa-jpl-naif-spice)), from the NASA JPL NAIF [generic kernels](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/) archive: `naif0012.tls` (leap seconds), `de440s.bsp` (Sun, Earth and Moon positions), `moon_pa_de440_200625.bpc` (lunar orientation), `moon_de440_250416.tf` (lunar frames), `pck00011.tpc` (radii and constants).

- Express the site in the **ME** frame defined by the frames kernel. Use `MOON_ME_DE440_ME421`: it is DE440's ME frame aligned to DE421's, which matches the frame stated for product 90. The pinned frames kernel defines it as frame ID 31009, with `MOON_ME` as a fixed alias. Don't mix PA and ME: they differ by a sub-km surface offset.
- Compute **topocentric** apparent vectors from the surface point to the Sun and to Earth's center. Use `spkcpo` / `azlcpo` (constant-position observer), with light time and stellar aberration (`LT+S`). The Earth parallax from the surface is ~0.26° ([reference-numbers.md](reference-numbers.md)), so a Moon-centered vector is wrong at the margins used here.
- Local frame: up = the ellipsoid/sphere normal at the site; azimuth clockwise from local north; elevation above the local horizontal plane.
- At the exact pole, north is undefined. Define azimuth for |lat| > 89.99° as measured from the direction of the 0° meridian, and document it.
- Cross-check: [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/), with a topocentric observer on the Moon (`CENTER='coord@301'`, `COORD_TYPE='GEODETIC'`, `SITE_COORD='lon,lat,alt'`) for 2–3 instants per site. They should agree to ≲0.01°.
  - **First confirm which Moon body-fixed frame Horizons uses for `coord@301`** (Horizons documentation). If it is not ME, convert the site to that frame before querying. A ~300 m site offset tilts local vertical by ~0.01°, which is the whole budget.

## 3. Visibility

Let `c(t) = body_elev(t) − skyline(body_az(t))` be the clearance of the body's **center** above the skyline.

- **Sun:** angular radius r☉ = 0.2666° (computed per instant from the distance if desired). The visible fraction uses the circular-segment area (horizon treated as locally straight):
  `x = clamp(−c/r, −1, 1);  f = (acos(x) − x·√(1−x²)) / π`
  - "Sunlit (any)" = f > 0. "Fully lit" = f ≥ 0.999.
- **Earth:** angular radius r⊕ ≈ 0.90–1.00° (from the distance). The rules ([metrics.md](metrics.md#earth-visibility-rules)):
  - `center` (default headline): c ≥ margin
  - `any_sliver`: c > −r⊕ (matches PGDA's Earth-visibility definition)
  - `full_disk`: c ≥ r⊕
- Interpolate the skyline linearly in azimuth. When steep terrain is narrower than the disk, the straight-horizon assumption undercounts the error. Note it in the warnings.

## 4. Events

Find sign changes of the relevant predicate on the sample grid, then **bisect** each transition to ≤60 s. Event semantics are in [metrics.md](metrics.md#events).

## 5. Precision targets

| Quantity | Target |
| --- | --- |
| Sun/Earth az–el vs Horizons | ≤ 0.01° |
| Skyline vs a reference or published horizon | ≤ 0.1° typical (DEM-limited) |
| Event times | ≤ 1 min after bisection (model-limited, not sampling-limited) |
| Convergence | Halving Δt or Δaz changes the summary metrics by < 1 percentage point |

These are targets, not achieved results. The skyline target may not hold when the horizon is close. Barker et al. (2021) report height errors of about 0.30–0.50 m RMS for their 5 m site maps ([NTRS 20205009660](https://ntrs.nasa.gov/citations/20205009660), read 2026-11-09); a 0.4 m height error is 0.23° at 100 m and 0.02° at 1 km. Report an error range for near-field horizons.

## Validation

1. Ephemeris vs Horizons (above).
2. Long-run % sunlit and % Earth-visible vs the PGDA average-visibility maps ([PGDA product 69](https://pgda.gsfc.nasa.gov/products/69)) at the same pixel. As read on 2026-11-02, product 69 averages hourly steps over 18.6 years, uses its own horizon method, counts Earth as visible if any part of its disc is unobscured (`any_sliver`), and does not state an observer height. Run a matched definition, or report the comparison as qualitative, and note the 2 m observer height used here.
3. Optional: compare a predicted shadow direction and coverage with an LROC NAC image at its acquisition time.
4. Skyline uncertainty: sample the LOLA height-error layers (`LDEM_*_ERR`) along the rays that set the horizon and report the resulting elevation spread.

Record validation results in a new `docs/science/validation.md` on the first run, with run provenance.

## Not covered yet

Optional extension methods (relay coverage, mast height and placement, rover reachability) and any external research engine interface are outside the baseline. They are specified with their components, after the baseline works end to end.
