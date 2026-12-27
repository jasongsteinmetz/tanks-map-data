# Tanks map data

Saved map data for the map maker of the browser game Tanks ([playyourmap.com](https://playyourmap.com)). The files are in the release [`mapdata`](https://github.com/jasongsteinmetz/tanks-map-data/releases/tag/mapdata), and the game downloads them from there. This repository holds no game code.

Streets, buildings, water, ground cover, trees and heights around the middle of the 100 largest cities of the United States, for the maps of the game. A job replaces the files when Overture Maps puts out a new edition.

- Streets, buildings, water, ground cover and trees: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [Overture Maps Foundation](https://overturemaps.org), with buildings and heights from Microsoft, [Esri Community Maps](https://communitymaps.arcgis.com) contributors ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) and the US Geological Survey, and corrections from TomTom. Each file names its sources. These files are a derived database, available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL).
- Heights of the ground: 3D Elevation Program of the US Geological Survey, public domain.

## Files

- `manifest.json` lists the cities and names the other files.
- `<city>-<state>.<edition>.json.gz` is one city, 8 km by 8 km.
- `index.<edition>.json.gz` finds places outside of these cities in Overture Maps.
- `spots.<edition>.json.gz` holds neighborhoods and districts.
