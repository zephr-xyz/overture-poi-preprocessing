# Overture POI Preprocessing

Preprocessed entrance positions for Overture Maps POIs in Boulder and Jefferson County, Colorado.

## What is this?

Raw [Overture Maps](https://overturemaps.org/) POI locations are centroids — often landing on roads, parking lots, or building interiors rather than actual entrances. This dataset provides corrected entrance positions snapped to building facades using OpenStreetMap data and geometric heuristics.

## Coverage

| County | POIs | Buildings | OSM Confirmed | Tiles (z14) |
|--------|------|-----------|---------------|-------------|
| Boulder | 18,570 | 135,727 | 1,550 | 337 |
| Jefferson | 26,094 | 236,329 | 1,770 | 313 |
| **Total** | **44,664** | **372,056** | **3,320** | **650** |

## Key Statistics

| Metric | Value |
|--------|-------|
| Raw Overture centroids outside all buildings | 45.3% |
| POIs with facade entrance (moved from centroid) | 85.4% |
| POIs with corridor/indoor entrance | 0.1% |
| POIs with shared co-tenant entrance | 58.9% |
| OSM-confirmed entrances | 7.4% |
| Median entrance displacement from centroid | 12.4m |

## Data Format

Tiles are z14 slippy map tiles in JSON format, organized as `z14/{tile_filename}.json`.

Each tile contains a `waypoints` array. Each waypoint has:

| Field | Description |
|-------|-------------|
| `id` | Overture GERS ID |
| `name` | POI name |
| `latitude`, `longitude` | Raw Overture centroid |
| `entrance_lat`, `entrance_lon` | Corrected entrance position |
| `address` | Street address |
| `types` | Overture category |
| `overture_building_id` | Assigned building GERS ID |
| `c` | Enrichment context (see below) |

### Enrichment context (`c` field)

| Key | Description |
|-----|-------------|
| `et` | Entrance type: `facade`, `corridor`, or `centroid` |
| `es` | Entrance street name |
| `fb` | Facade bearing (degrees) |
| `fc` | Facade cardinal direction (N, NE, E, etc.) |
| `vt` | Venue type: `office` or `storefront` |
| `osm` | OSM-confirmed entrance (boolean) |
| `ot` | OSM match tier (1-7) |
| `ct` | Co-tenant names at shared entrance |
| `bt` | Building tenant names |
| `asm` | Address-street mismatch flag |

## Pipeline

Entrances are computed by the [facade-poi-preprocessing](https://github.com/zephr-xyz/facade-poi-preprocessing) pipeline:

1. **OSM name matching** (7-tier fuzzy match to OpenStreetMap POI nodes)
2. **Building edge labeling** (match edges to nearest parallel road)
3. **Shared wall detection** between adjacent buildings
4. **Occlusion filtering** (edges facing into neighboring buildings)
5. **Perpendicular facade snap** with interior wall penalty
6. **Interior building reassignment** (enclosed buildings to street-facing neighbors)
7. **Co-tenant entrance grouping** (same address = same entrance)
8. **Indoor corridor snap** (mall POIs to OSM highway=corridor ways)
9. **Nav context enrichment** (facade bearing, venue type, co-tenants)

## Download

### From GitHub Releases

Download the latest release zip from the [Releases](https://github.com/zephr-xyz/overture-poi-preprocessing/releases) page.

### From S3

```bash
aws s3 sync s3://zephr-mapillary-cache/production-tiles-v2/z14/ ./z14/
```

## Explorer

Browse the data interactively: [Knowledge Graph Explorer](https://zephr-xyz.github.io/knowledge-graph-explorer/)

## Data Sources

- [Overture Maps](https://overturemaps.org/) release `2026-03-18.0` (POIs, buildings, roads, addresses)
- [OpenStreetMap](https://www.openstreetmap.org/) via Overpass API (POI nodes, indoor corridors)

## License

The POI and building data is derived from Overture Maps (ODbL) and OpenStreetMap (ODbL). See [Overture Maps License](https://docs.overturemaps.org/attribution/) and [OSM License](https://www.openstreetmap.org/copyright).
