# Data sources

Scientific inputs for the baseline: what each file is, where it comes from, how it is pinned, where it lives at runtime, and what has actually been checked. Large files never go into Git; they are fetched by script and verified against pinned checksums.

Before choosing more datasets, check the Resources tab of the official challenge page (not part of the statement PDF). If NASA recommends different datasets, prefer theirs and update this file.

## Pinned assets

The pinned set is defined in [services/scienceAssets.manifest.json](../../services/scienceAssets.manifest.json) (path relative to the asset root, size in bytes, SHA-256). The default asset root is `services/missionScience/data/raw/` (ignored by Git).

| File (under the asset root) | Size (bytes) | SHA-256 | Source | Role |
| --- | --- | --- | --- | --- |
| `spice/naif0012.tls` | 5,257 | `678e32bd…600a039b` | [NAIF LSK](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/lsk/naif0012.tls) | Leap seconds (UTC ↔ TDB) |
| `spice/pck00011.tpc` | 131,226 | `3dff7b1d…0ee28bb1` | [NAIF PCK](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/pck/pck00011.tpc) | Body radii and constants |
| `spice/de440s.bsp` | 32,726,016 | `c1c7feea…260a49f2` | [NAIF SPK](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/planets/de440s.bsp) | Sun, Earth and Moon positions |
| `spice/moon_pa_de440_200625.bpc` | 12,863,488 | `60cd55aa…dfaf783f` | [NAIF PCK](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/pck/moon_pa_de440_200625.bpc) | High-accuracy lunar orientation (PA frame) |
| `spice/moon_de440_250416.tf` | 19,478 | `a47c71e9…9f9cf768` | [NAIF FK](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/fk/satellites/moon_de440_250416.tf) | Lunar frames, including `MOON_ME_DE440_ME421` |
| `spice/moon_080317.tf` | 21,437 | `78732477…2e8c7993` | [NAIF FK](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/fk/satellites/moon_080317.tf) | Older DE421-based lunar frames |
| `spice/moon_pa_de421_1900-2050.bpc` | 1,770,496 | `656f9061…397520cf` | [NAIF PCK](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/pck/moon_pa_de421_1900-2050.bpc) | Older DE421-based lunar orientation |
| `lola/LDEM_80S_80MPP_ADJ.TIF` | 189,158,392 | `82030dcb…d6beee5a` | [PGDA LOLA](https://pgda.gsfc.nasa.gov/data/LOLA_20mpp/LDEM_80S_80MPP_ADJ.TIF) | Terrain south of 80°S at 80 m (mid field, about 15–100 km) |
| `lola/LDEM_60S_240MPP_ADJ.TIF` | 218,961,039 | `3f966325…8cec8b34` | [PGDA LOLA](https://pgda.gsfc.nasa.gov/data/LOLA_20mpp/LDEM_60S_240MPP_ADJ.TIF) | Terrain south of 60°S at 240 m (far field, about 100–200 km) |

Digests are shortened to their first and last eight hex digits; the manifest holds the full values.

The baseline method ([method.md](../science/method.md)) uses the first five kernels and both terrain files. The two DE421-based kernels are pinned for frame comparisons and are not needed by the baseline method.

### Fetching and verifying

From the repository root, with `curl` and Python 3.11 or newer:

```bash
mkdir -p services/missionScience/data/raw/spice services/missionScience/data/raw/lola
N=https://naif.jpl.nasa.gov/pub/naif/generic_kernels
P=https://pgda.gsfc.nasa.gov/data/LOLA_20mpp
cd services/missionScience/data/raw
curl -fL --retry 5 -o spice/naif0012.tls $N/lsk/naif0012.tls
curl -fL --retry 5 -o spice/pck00011.tpc $N/pck/pck00011.tpc
curl -fL --retry 5 -o spice/de440s.bsp $N/spk/planets/de440s.bsp
curl -fL --retry 5 -o spice/moon_080317.tf $N/fk/satellites/moon_080317.tf
curl -fL --retry 5 -o spice/moon_pa_de421_1900-2050.bpc $N/pck/moon_pa_de421_1900-2050.bpc
curl -fL --retry 5 -o spice/moon_de440_250416.tf $N/fk/satellites/moon_de440_250416.tf
curl -fL --retry 5 -o spice/moon_pa_de440_200625.bpc $N/pck/moon_pa_de440_200625.bpc
curl -fL --retry 5 -C - -o lola/LDEM_80S_80MPP_ADJ.TIF $P/LDEM_80S_80MPP_ADJ.TIF
curl -fL --retry 5 -C - -o lola/LDEM_60S_240MPP_ADJ.TIF $P/LDEM_60S_240MPP_ADJ.TIF
cd -
python scripts/prepareScienceAssets.py
```

[scripts/prepareScienceAssets.py](../../scripts/prepareScienceAssets.py) checks every file's size and SHA-256 against the manifest and stops at the first difference. It prints `Verified 9 pinned scientific assets at …` only when all nine match. A teammate's verified copy can be used instead of downloading: `python scripts/prepareScienceAssets.py --source-root <folder with spice/ and lola/>` copies each file and still checks its hash.

The PGDA server can be slow for a single connection. The terrain files support HTTP range requests, so a download can be resumed (`curl -C -`) or split into ranges.

Last verified: 2026-11-14. All nine files were downloaded from the URLs above and passed `prepareScienceAssets.py` (9 of 9); the remote sizes reported by both servers matched the manifest before download.

### Analysis environment

The analysis code lives in `ds/` (Python 3.12, locked with uv in [ds/uv.lock](../../ds/uv.lock)). [ds/pipeline/fetch.py](../../ds/pipeline/fetch.py) fetches its inputs into `ds/data/` (ignored by Git) and pins each file's SHA-256 in `ds/data/checksums.json` on first fetch; a later run fails if a file's digest changes. Its Moon kernel set (`MOON_KERNELS`) is the first five kernels above, so the verified copies can be placed in `ds/data/` instead of downloading them again. The two terrain files above are also in `LOLA_DEMS`.

If `rasterio` reports that `proj.db` "comes from another PROJ installation", another program's `PROJ_LIB` or `PROJ_DATA` environment variable is overriding the PROJ data that ships with `rasterio`. Unset it for the command, for example `env -u PROJ_LIB -u PROJ_DATA python …`.

`fetch.py` also names sources that no code in this repository uses yet; they are documented here when their component is added:

- PGDA product 69 average Sun and Earth visibility maps south of 85°S (`ILLUMINATION_MAPS`), for validation.
- The 20 m LOLA south-pole grid (`LOLA_20M_URL`), read in windows over HTTP range requests rather than downloaded whole.
- An Earth orientation kernel and Copernicus 30 m Earth DEM tiles, for Earth comparison sites.
- Imagery for a space scene (NASA GIBS, NASA Blue Marble clouds, an SVS star map and the daily SDO/HMI Sun image).

## Terrain: NASA Goddard PGDA, LOLA

Source: [PGDA product 90](https://pgda.gsfc.nasa.gov/products/90), LOLA south-pole digital elevation models. Cite: Barker et al. 2023, "A New View of the Lunar South Pole from LOLA", *Planet. Sci. J.* 4, 183, [doi:10.3847/PSJ/acf3e1](https://doi.org/10.3847/PSJ/acf3e1); data DOI 10.60903/gsfcpgda-lola-spole. Background: Barker et al. 2021, [NTRS 20205009660](https://ntrs.nasa.gov/citations/20205009660).

Read from the two pinned files on 2026-11-14 (file metadata, not the product page):

| Property | `LDEM_80S_80MPP_ADJ.TIF` | `LDEM_60S_240MPP_ADJ.TIF` |
| --- | --- | --- |
| Projection | `+proj=stere +lat_0=-90 +lat_ts=-90 +lon_0=0 +R=1737400 +units=m` | same |
| Grid | 7,600 × 7,600 px, 80 m, ±304 km (edge at 80.0°S) | 7,760 × 7,760 px, 240 m, ±931.2 km (edge at 60.0°S) |
| Values | float32 heights in metres, NaN fill, area pixels | same |
| Height range in the label | −7,295.5 to 7,026.3 m | −9,127.1 to 7,024.8 m |
| Layout | tiled 512 × 512, deflate, overviews 2–16 | same |

- The reference sphere radius, 1737.4 km, is stated in each file's projection, so heights are relative to that sphere.
- The files do not name a lunar body-fixed frame. The frame (MOON_ME of the DE421 ephemeris) is known only from the product 90 page, read 2026-11-02.
- At four shared points (90°S; 85°S 0°E; 82°S 90°E; 80.5°S 200°E) the two grids differ by 1.3–25.2 m, as expected for 80 m against 240 m pixels.

Other LOLA products the method may need later (not pinned, not downloaded; sizes from the server's `Content-Length`, 2026-11-14):

| File | Size (bytes) | Use |
| --- | --- | --- |
| `LDEM_80S_20MPP_ADJ.TIF` | 2,696,082,051 | Near field to about 15 km; read in windows, not downloaded whole |
| `LDEM_75S_30MPP_ADJ.TIF` | 2,802,850,273 | Sharper mid field north of 80°S |
| `LDEM_60S_60MPP_ADJ.TIF` | 3,089,110,093 | Sites near 70°S |
| `LDEM_*_ADJ_ERR.TIF` (e.g. `LDEM_80S_80MPP_ADJ_ERR.TIF`, 254,808,965) | — | Height uncertainty, for skyline error ranges |

### LOLA accuracy (published values, read 2026-11-09)

From Barker et al. 2021 ([NTRS 20205009660](https://ntrs.nasa.gov/citations/20205009660)) and Barker et al. 2023 ([NTRS 20230014419](https://ntrs.nasa.gov/citations/20230014419)):

| Quantity | Published value | Applies to |
| --- | --- | --- |
| Track position error | About 10–20 cm horizontal and 2–4 cm vertical | 5 m site maps (2021) |
| Track position error | 1 m horizontal and 0.15 m vertical, stated as conservative | Polar maps of product 90 (2023) |
| Frame alignment | A few metres, MOON_ME of DE421 against the principal-axis frame | Coordinates in the LOLA maps |
| Height error | About 0.30–0.50 m RMS | 5 m site maps |
| Slope error | About 1.5–2.5° RMS | 5 m site maps |
| Pixels with no LOLA spot | About 90%, filled by interpolation | 5 m site maps |
| Near horizon distance | About 100 m, sometimes tens of metres, up to about 1 km | Site 1 analysis (2021) |
| Far horizon distance | About 50–200 km | Site 1 analysis (2021) |

The 2021 paper describes terrain uncertainty as having an "almost negligible" effect on illumination at 5 m above the surface; the default observer height here is 2 m, closer to the sensitive case. Its uncertainty model does not include boulders. A typical height error for the 20 m grid has not been extracted here.

## Geometry: NASA JPL NAIF SPICE

Source: the NAIF [generic kernels](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/) archive, read with `spiceypy`. Cross-check with [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/).

Checked on 2026-11-14 by loading the pinned kernels with `spiceypy` 8.3.0 (CSPICE N0067) from the locked environment:

- `moon_de440_250416.tf` defines `MOON_ME_DE440_ME421` (frame ID 31009). `MOON_ME` (31001) is a fixed alias of it: the rotation between the two is the identity.
- The rotation between `MOON_PA_DE440` and `MOON_ME_DE440_ME421` is 0.0289°, about 875 m at the lunar surface, which is why PA and ME must not be mixed.
- `pck00011.tpc` gives the Moon's radii as 1737.4 km on all three axes.
- Coverage: `de440s.bsp` covers the Moon from 1849-12-25 to 2150-01-21; `moon_pa_de440_200625.bpc` covers lunar orientation from 1549-12-30 to 2650-01-24.
- Sanity check only, not a result: the Earth–Moon centre distance on 2026-11-14 00:00 UTC is 405,584 km, inside the 356,000–407,000 km range of the lunar orbit.

## Validation reference: PGDA illumination maps

Source: [PGDA product 69](https://pgda.gsfc.nasa.gov/products/69). Not downloaded yet. As read on 2026-11-02: average Sun visibility and average Earth visibility maps from hourly steps over 18.6 years, polar stereographic with a 1737.4 km reference radius. Earth counts as visible "if any part of its disc is not obscured" (the `any_sliver` rule). The observer height is not stated, so a comparison with the 2 m default here is approximate.

| File | Use |
| --- | --- |
| `AVGVISIB_85S_060M_201608.TIF` | Average Sun visibility south of 85°S, 60 m |
| `AVGVISIB_85S_060M_201608_EARTH.TIF` | Average Earth visibility south of 85°S, 60 m |
| `AVGVISIB_75S_120M_201608*.TIF`, `AVGVISIB_65S_240M_201608*.TIF` | The same to 75°S (120 m) and 65°S (240 m) |

## Reference pages

[CLPS overview](https://www.nasa.gov/reference/commercial-lunar-payload-services/) · [NASA SVS south-pole lighting](https://svs.gsfc.nasa.gov/5228) · [LRO data products](https://science.nasa.gov/mission/lro/data-products/) · [Moon Trek](https://trek.nasa.gov/moon/)
