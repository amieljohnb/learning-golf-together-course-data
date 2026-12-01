# Learning Golf Together: course map data

Golf course geometry (tees, greens, pins, fairways, bunkers, water and hole lines) used by the Learning Golf Together app for GPS distances on the course.

| File | Course |
|---|---|
| `packs/canberra-public-golf.json` | Canberra Public Golf (ACT) |
| `packs/canterbury-public-golf.json` | Canterbury Public Golf (NSW), hole lines only |
| `packs/port-kembla-golf.json` | Port Kembla Golf (NSW) |

## Australia (`directory.json`, `packs/au/`)

- `directory.json`: every named golf course in Australia in OpenStreetMap (1,242 on 2 December 2026): id, name, place, centre, how many holes are mapped, and whether there's a hole map or just the course outline.
- `packs/au/<id>.json`: a pack for each course with mapped holes (431). The app downloads one when a golfer picks that course.

Built by `courses/tools/build_directory.py` in the app's repository from a state-by-state Overpass fetch. Holes are grouped from OSM `golf=hole` lines (by `ref`), with tees, greens, pins, fairways, bunkers and water assigned to the nearest hole.

Each pack holds OpenStreetMap geometry only, as `[lat, lon]` pairs. Pars, stroke indexes, lengths and ratings are not included: they come from each club's scorecard.

## Licence

This data is derived from OpenStreetMap and is © OpenStreetMap contributors. It is made available under the Open Database Licence (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/. Any rights in the individual contents of the database are licensed under the Database Contents Licence: https://opendatacommons.org/licenses/dbcl/1-0/.

Changes from OpenStreetMap: features were grouped by hole, and Canberra Public's hole 4 reflects the current 130 m par 3 layout (OpenStreetMap still shows the old par 5).

See https://www.openstreetmap.org/copyright for more about OpenStreetMap's licence.
