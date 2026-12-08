# The six PNOA-LiDAR surveys over the Pajares frame

This file is the passport of every survey used by canopy-growth: when it was flown over the study frame, with which aircraft and scanner, and the settings that decide the width of a strip and the density of its points. It is step 1 of the solution plan ("strip passport"): the date gives the season, and the density tells how much an older, sparser survey may underestimate tree height.

Study frame: X 270 000-278 000 m, Y 4 759 000-4 767 000 m, ETRS89 / UTM zone 30N (EPSG:25830); ground from 704 to 2029 m.

## Sources

The values come from the strip tables in the CNIG archives "Calibraciones y fechas" of each coverage:

| Coverage | Archive | Bytes | Updated |
|---|---|---|---|
| 1st | `Calibraciones_y_fechas_LIDAR_1_cobertura.zip` | 45 153 537 | 2019-10-03 |
| 2nd | `Calibraciones_y_fechas_LIDAR_2_cobertura.zip` | 767 804 340 | 2026-10-01 |
| 3rd | `Calibraciones_y_fechas_LIDAR_3_cobertura.zip` | 195 929 692 | 2026-11-17 |

Download page: Centro de Descargas CNIG, each LiDAR coverage, auxiliary content (https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura, ...-segunda-cobertura, ...-tercera-cobertura). Licence CC-BY-4.0; attribution as in `docs/data.md`.

All 56 strips that reach the frame, with the source file of every row, are listed in the book repository: https://github.com/ElviraGD-lab/field-to-code-lidar/blob/main/code/ch02/pajares_strips.csv. A strip is listed when its axis crosses the frame (45 strips) or when its band reaches the frame (11 more), the band being the axis widened by half a swath with the ground at 704 m, the lowest point of the frame.

## Passport

Flight height above sea level is the mean of the strips whose axis crosses the frame. Swath and density are computed for ground at 1367 m, the middle of the frame's height range:

```
h_agl   = h_asl - z_ground
swath   = 2 * h_agl * tan(fov / 2)
density = prf / (speed * swath)      # first returns per m2, one strip, no overlap
```

| Survey | Dates over the frame | Aircraft | Scanner | h_asl, m | fov | prf, kHz | Speed, kn | Swath, m | Density, pts/m2 | Lot density, pts/m2 |
|---|---|---|---|---|---|---|---|---|---|---|
| Asturias 2012 (1st) | 2012-07-16, 2012-07-17; one strip 2012-08-26 | Azt | LiteMapper6800 | 2749 | 60 | 70 | 120 | 1596 | 0.71 | 0.5 |
| Castilla y Leon 2010 (1st) | 2010-10-26; north-west corner of the frame not covered by any axis | C-421 | Leica ALS50 SN 073, calibrated 2010-04-29 | 4845 / 4300 | 26 / 36 | 68.2 / 79 | 150 | 1606 / 1906 | 0.55 / 0.54 | 0.5 |
| Asturias 2020-21 (2nd) | not recorded: plan lines only | - | Optech, one of two calibrated sensors | plan: 2000 above ground | 48 | 200 | - | 1781 (plan) | 1.36 (plan) | 1 |
| Castilla y Leon 2021 (2nd) | 2021-07-19; one strip 2021-10-07 | EC-ERS | Optech Galaxy T2000, calibrated 2020-12 | 4410 | 50 | 700 | ~159 | 2838 | 3.0 | 2 |
| Asturias 2024 (3rd) | 2024-08-19; two strips 2025-08-03 | F-HVEY | Optech Galaxy T2000 SN 5060463 | 3655 | 42 | 500 / 600 | 120 | 1757 | 4.6 / 5.5 | 5 |
| Castilla y Leon 2025 (3rd) | 2025-09-26, 2025-09-30 | EC-ERS | Optech Galaxy T2000 SN 5060503, calibrated 2024-07 | 3790 | 36.5 | 900 | ~159 | 1598 | 6.9 | 5 |

## Notes and open questions

- Units are not uniform across the tables. Pulse rate appears as text in kHz, in Hz and in kHz; all values above are in kHz. Speed is in knots: for Castilla y Leon 2021, strip 171, the axis length and flight time give 160.0 kn, the value in the table. The speed of 120 kn in the Asturias 2012 table is nominal; axis length and time give 108.6-110.4 kn.
- The Asturias 2012 table gives both orthometric (`Ho_media`) and ellipsoidal (`he_media`) heights; over the frame they differ by 56.1-56.5 m, the geoid undulation. The other tables do not say which height they record (about 2 % of the height above ground).
- Asturias 2012 records a field of view of 60 degrees, while the 2012 specifications allow at most 50 degrees effective. To be checked on the scan angle of the points.
- Asturias 2020-21: only planned lines are published, so date and sensor over the frame are unknown. To be found from the GPS time of the points.
- Castilla y Leon 2010: the axes of strips 44-48 start at X ~ 272 200, so no axis crosses the north-west corner of the frame. Whether that corner has points, and from which day, is to be checked on the points.
- Point source IDs in the LAZ files do not match the strip numbers of the tables; to be resolved when the files are read.
- The density is a first-order estimate: it ignores side overlap and assumes one first return per pulse. The real density is measured on the points.
