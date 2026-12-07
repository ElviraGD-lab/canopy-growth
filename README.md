# canopy-growth

[![DOI](https://zenodo.org/badge/1436865055.svg)](https://doi.org/10.5281/zenodo.23856842)

**Canopy Growth from Repeated Airborne LiDAR** — how fast the forest grows, measured from the
free national LiDAR surveys of Spain (PNOA), with an honest statement of where the old surveys
do not allow it.

> **Status: early development.** Version 0.1.0 is the project skeleton: package, tests and
> continuous integration. Nothing is computed yet; the data step (3.1) comes next.

Part of the **Pajares** project — three open tools for forests and power lines in Spain:
`canopy-growth`, `storm-forest-damage`, `powerline-treefall-risk`.

## Tutorial (ES/EN)

The open book [*From Field to Code: LiDAR from Scratch*](https://elviragd-lab.github.io/field-to-code-lidar/)
builds this tool step by step, in Spanish and English: what LiDAR measures, how to read the PNOA
surveys, PDAL, ground and canopy height models, and every check of this repository. It is book 5
of the series [*From Field to Code*](https://elviragd-lab.github.io).

## What it gives

- A map of **canopy height growth in m/yr with an interval** (20–30 m cells); separately —
  regrowth in line corridors, corridor edges and undisturbed forest.
- A **passport of every survey strip**: usable, corrected or excluded — and why.
- A **report on where the numbers can be trusted**.
- For non-programmers — a **QGIS plugin** (planned): draw an area, press "Calculate". For technical
  users — a Python package and command line.

## What it does not promise

- The growth of an individual tree.
- A replacement for companies' own corridor flights (15–25 points/m²).
- The cause of growth.
- A forecast beyond continuing the measured rate.

## Where it is tested

| Site | Why |
|---|---|
| Puerto de Pajares (pilot), ETRS89 / UTM 30N (EPSG:25830), X 270 000–278 000, Y 4 759 000–4 767 000 | Atlantic mountain forest, two survey series on both sides of the pass |
| Northern Galicia (second main site) | fast-growing eucalyptus and pine; a blind run with the same code and the same parameters, fixed before the site frame is chosen |
| A Mediterranean site (optional, outside the core) | other climate — blind transfer |

## How the results are checked

Every step writes a number that can fail, and the pass/fail thresholds are committed in
`config/acceptance.yaml` **before** any result is computed. Checks include a known-answer test,
a noise estimate from two surveys close in time, stable surfaces (roads, roofs, rock), and the
National Forest Inventory tables.

All three national coverages are used in each survey series. The growth rate of a cell is the
slope of a line through the three dates; the middle coverage gives a closure check — how far it
lies from the line between the first and the last survey. Surveys are aligned horizontally as
well as vertically before any height is compared: on a 30° slope a horizontal offset of 0.3 m
is a height error of about 0.17 m.

The study plan was preregistered on OSF on 7 December 2026, before any growth was computed:
https://doi.org/10.17605/OSF.IO/8ZJ2P. Any change to the registered plan is recorded with its
date and reason in [`docs/deviations.md`](docs/deviations.md).

## Install (development)

```bash
conda env create -f environment.yml
conda activate canopy-growth
pip install -e . --no-deps
pytest
```

## Data

No LiDAR data is stored in this repository. PNOA tiles come from the download centre of CNIG
(https://centrodedescargas.cnig.es); whether the tool fetches them itself or reads them from a
local folder is decided in the data step (3.1).
PNOA data: "LiDAR-PNOA-cob<coverage> <year> CC-BY 4.0 scne.es", for example "LiDAR-PNOA-cob3 2022-2025 CC-BY 4.0 scne.es"; products built from them: the same words after "Obra derivada de" (wording given by CNIG on the page of each coverage).
Every data set the tool uses, what it is for, its source, format and licence: [docs/data.md](docs/data.md).

## Licence

- Code — [Apache-2.0](LICENSE).
- Documentation and derived data — [CC BY 4.0](LICENSE-docs).
- The QGIS plugin (when added) — GPL v2 or later, as QGIS requires.

## Citation

See [`CITATION.cff`](CITATION.cff) or the "Cite this repository" button on GitHub. Each release
will have its own DOI on Zenodo.

## Support and contributing

Questions, bugs and ideas — [GitHub Issues](https://github.com/ElviraGD-lab/canopy-growth/issues).
See [CONTRIBUTING.md](CONTRIBUTING.md).

## Author

Elvira Gayanova — geodetic engineer, Asturias, Spain.
