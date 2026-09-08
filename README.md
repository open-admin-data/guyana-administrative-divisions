# Guyana Administrative Divisions / Guyana



## Overview

| Item | Details |
|------|---------|
| Region | 10 |
| Sub-region | 27 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/gy](https://openadmindata.org/gy/) |
| API | [openadmindata.org/api/gy](https://openadmindata.org/api/gy/) |
| Flag | [PNG](https://onlygames.me/flags-png/gy/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Guyana National Anthem MP3](https://onlygames.me/national-anthems/gy/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/guy) · [Population](https://nationdata.org/population/country/guy) — via [NationData.org](https://nationdata.org) |

## Browse by Region

| # | Region | Sub-regions | Link |
|---|----|----|------|
| 1 | Essequibo Islands-West Demerara | 4 | [Browse](divisions/essequibo-islands-west-demerara-gy03/) |
| 2 | Upper Demerara-Berbice | 2 | [Browse](divisions/upper-demerara-berbice-gy10/) |
| 3 | Potaro-Siparuni | 2 | [Browse](divisions/potaro-siparuni-gy08/) |
| 4 | Pomeroon-Supenaam | 2 | [Browse](divisions/pomeroon-supenaam-gy02/) |
| 5 | Barima-Waini | 2 | [Browse](divisions/barima-waini-gy01/) |
| 6 | East Berbice-Corentyne | 7 | [Browse](divisions/east-berbice-corentyne-gy06/) |
| 7 | Demerara-Mahaica | 2 | [Browse](divisions/demerara-mahaica-gy04/) |
| 8 | Mahaica Berbice | 2 | [Browse](divisions/mahaica-berbice-gy05/) |
| 9 | Upper Takutu-Upper Essequibo | 2 | [Browse](divisions/upper-takutu-upper-essequibo-gy09/) |
| 10 | Cuyuni-Mazaruni | 2 | [Browse](divisions/cuyuni-mazaruni-gy07/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-region.json](data/all-region.json) | JSON | All 10 region records |
| [all-sub_region.json](data/all-sub_region.json) | JSON | All 27 sub-region records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-region.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['sub_region']} sub-regions")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-region.json", "utf-8"));
console.log(`Total: ${data.length} regions`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=region, 2=sub-region |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{region-slug}/
```

Sub-regions are listed inline in each region's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-region links
- [Per-region data](docs/llms-full/) — Full data by region

## Citation

```
Guyana Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/guyana-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
