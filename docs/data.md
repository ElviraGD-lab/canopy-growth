# Data used by canopy-growth

Every data set here answers one part of the calculation

```
rate = (h_new - h_old) / years
```

where `h_new` and `h_old` are canopy heights in a newer and an older survey and `years` is the number of growing seasons between them. A data set that does not answer one of these parts is not used.

The data are not stored in this repository. This file says where each set comes from, how to get it, what format it has and on which terms it may be used.

## Data sets

| Data | Used for | Publisher | Source | Format, CRS | Licence (SPDX) | Attribution |
|---|---|---|---|---|---|---|
| PNOA-LiDAR point clouds, coverages 1-3, Asturias and Castilla y León | ground and canopy height at three dates | IGN, CNIG | [1] | LAZ; ETRS89 / UTM 30N (EPSG:25830) | CC-BY-4.0 | "LiDAR-PNOA-cob1 2012 CC-BY 4.0 scne.es" (CNIG wording, one per coverage and year) |
| Flight strip tables and calibration reports | date and sensor of every strip | IGN, CNIG | [1] | shapefile, PDF | CC-BY-4.0 | same |
| PNOA-LiDAR technical specifications | allowed error of each survey | IGN | [2] | PDF | CC-BY-4.0 | same |
| MDT02, 2nd coverage | height check, slope, elevation belts | IGN, CNIG | [1] | raster 2 m; ETRS89 / UTM 30N (EPSG:25830) | CC-BY-4.0 | "MDT02-cob2 2015-2021 CC-BY 4.0 scne.es" |
| Mapa Forestal de España 1:25 000 (MFE25) | where the forest is and its main species | MITECO | [3] | vector layer | to be checked on download | to be checked |
| IFN4 growth tables | expected growth, order-of-magnitude check | MITECO | [4] | Excel tables | source must be cited | "Fuente: MITECO, IFN4" |
| European Forest Disturbance Atlas, v2.1.1 | where forest was lost between surveys | Viana-Soto, Senf (TUM) | [5] | raster 30 m; ETRS89-LAEA (EPSG:3035) | CC-BY-4.0 | authors, version, DOI |
| 400 kV power lines, OpenStreetMap | where the answer matters most | OpenStreetMap contributors | [6] | vector layer | ODbL-1.0 | "© OpenStreetMap contributors" |
| ITC-LAT 07 (Real Decreto 223/2008) | required distance from conductors to trees | BOE | [7] | legal text | official text | link to BOE |

## Notes

- The disturbance atlas uses the pan-European CRS EPSG:3035, not the CRS of the point clouds. It must be reprojected before it is compared with canopy heights.
- MDT02 is itself made from the ground points of the 2nd PNOA-LiDAR coverage. A height check against it is not fully independent of the lidar data.
- The disturbance atlas page shows that a newer version than 2.1.1 exists. The version used must be recorded with every result.
- ODbL: a map that shows OpenStreetMap lines needs the attribution. A database derived from OpenStreetMap data (for example, corrected tower positions) must be published under ODbL-1.0.
- The MFE25 licence was not found on its page. MFE25 is not used in any publication until its licence is checked.

## Sources

1. Centro de Descargas del CNIG: LiDAR 1st, 2nd and 3rd coverage; MDT02. https://centrodedescargas.cnig.es/CentroDescargas/lidar-primera-cobertura, https://centrodedescargas.cnig.es/CentroDescargas/lidar-segunda-cobertura, https://centrodedescargas.cnig.es/CentroDescargas/lidar-tercera-cobertura (accessed 2026-12-02).
2. PNOA, Instituto Geográfico Nacional. PNOA-LiDAR: Especificaciones técnicas. https://pnoa.ign.es/web/portal/pnoa-lidar/especificaciones-tecnicas (accessed 2026-12-02).
3. MITECO. Mapa Forestal de España a escala 1:25.000 (MFE25). https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/mapa-forestal-espana/mfe_25.html (accessed 2026-12-02).
4. MITECO. Inventario Forestal Nacional. https://www.miteco.gob.es/es/biodiversidad/temas/inventarios-nacionales/inventario-forestal-nacional.html (accessed 2026-12-02).
5. Viana-Soto A., Senf C. European Forest Disturbance Atlas, version 2.1.1, 2024. Zenodo. https://zenodo.org/records/13333034 (accessed 2026-12-02).
6. OpenStreetMap. Copyright and License. https://www.openstreetmap.org/copyright (accessed 2026-12-02).
7. Real Decreto 223/2008, ITC-LAT 07. Consolidated text BOE-A-2008-5269. https://www.boe.es/eli/es/rd/2008/02/15/223/con (accessed 2026-12-02).
8. Wilkinson M. D. et al. 2016. The FAIR Guiding Principles for scientific data management and stewardship. Scientific Data 3: 160018. https://doi.org/10.1038/sdata.2016.18
9. Instituto Geográfico Nacional. Conditions of use of IGN-CNIG digital geographic information (Orden FOM/2807/2015). https://www.ign.es/web/resources/docs/IGNCnig/FOOT-Condiciones_Uso_eng.pdf
10. Open Data Commons. Open Database License (ODbL) v1.0. https://opendatacommons.org/licenses/odbl/1-0/
