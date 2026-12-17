# Dataset Instructions

The raw dataset file `quakes_2015_2025_M4plus.csv` (30.52 MB, 167,673 events) is excluded from Git via `.gitignore` to keep the repository lightweight.

## Source
- **Provider:** USGS ComCat Global Earthquake Catalog
- **Filter:** `M >= 4.0`, `2015-01-01` to `2025-12-31`
- **API Endpoint:** https://earthquake.usgs.gov/fdsnws/event/1/query

## Setup
Place `quakes_2015_2025_M4plus.csv` in this directory (`dataset/quakes_2015_2025_M4plus.csv`).
`code/Earthquake_PGM_Project.ipynb` automatically checks `../dataset/quakes_2015_2025_M4plus.csv` when run from `code/`.
