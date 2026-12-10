# CampusMapPG

An accessible navigation app for the Gdańsk University of Technology (Politechnika Gdańska) campus,
helping wheelchair users find **accessible building entrances** and step-free routes to reach them.

## Folder structure

```
data/
  raw/         # Raw data (Geoportal ms_budynki.gml, QuickOSM exports)
  processed/   # Layers edited in QGIS (.gpkg)
qgis/          # QGIS project files (.qgz) and styles (.qml)
app/           # App source code (coming later)
docs/          # Notes, tagging rules, screenshots
```

## Data

| File | Contents |
|---|---|
| `data/processed/kampus_highway_lines.gpkg` | Roads and footpaths (highway=footway, steps) |
| `data/processed/kampus_highway_points.gpkg` | Path points |
| `data/processed/kampus_highway_polygons.gpkg` | Pedestrian areas |
| `data/processed/kampus_entrance.gpkg` | Building entrances |
| `data/raw/ms_budynki.gml` | Building footprints (geoportal.gov.pl, EPSG:2180) |

### Entrance tags

| Field | Values |
|---|---|
| `wheelchair` | yes / limited / no |
| `ramp` | yes / no |
| `automatic_door` | yes / no |

Paths use `highway=footway`; stairs use `highway=steps`. Short path segments with a ramp may be tagged `ramp=yes`.

## Sources and license

- OpenStreetMap data © OpenStreetMap contributors, licensed under the [ODbL](https://www.openstreetmap.org/copyright).
- Building data: [geoportal.gov.pl](https://www.geoportal.gov.pl).
