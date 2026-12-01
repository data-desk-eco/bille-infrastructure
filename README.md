# Where is the Bille gas coming from?

Gas has bubbled from creeks, boreholes and compounds in Bille Town, Rivers State, Nigeria, since late October 2025. This notebook assembles the open data that bears on the source of that gas: wells, flow stations and pipelines; satellite flaring and methane detections; regulator incident records; and Sentinel-1 and Sentinel-2 change analysis around the seeps.

Published notebook: https://research.datadesk.eco/bille-infrastructure/

## What it shows

- A map of wells, pipelines, facilities, flare sites, methane plumes, incidents and surveyed seep positions around Bille, with satellite imagery and change overlays
- Flaring at the facilities nearest Bille: VIIRS Nightfire flare-nights per month, 2023 to August 2026
- Radar brightness at each well and flow station within 8 km (Sentinel-1 VV backscatter relative to its pre-October 2025 median)
- Mangrove greenness and water reflectance near the seeps relative to a control ring (Sentinel-2)
- Tables of ground survey air readings, nearby wells, NOSDRA oil spill incidents and a timeline of events

## Data

- Wells and pipelines from MapStand; flow stations from OGIM
- Flare sites and nightly detections from EOG VIIRS Nightfire, and methane plumes from IMEO, Carbon Mapper, SRON and Nature Trace, through the Data Desk archive
- Oil spill incidents from the NOSDRA oil spill monitor
- Seep positions and handheld air readings from a May 2026 ground survey for Source International
- EMIT methane enhancement (NASA LP DAAC), Sentinel-1 RTC (Microsoft Planetary Computer) and Sentinel-2 L2A (AWS open archive); derived tables are loaded into `data/data.duckdb`

## Working on it

- `make etl` — fetch pipelines, wells, spills, archive flares and satellite scenes, and build the image composites (run locally)
- `make data` — rebuild `data/data.duckdb` from the fetched files
- `make preview` — local preview
- `make build` — build the page

Method decisions and data notes are in `AGENTS.md`.
