# Kigali in 3D

An interactive 3D map of Kigali: hills with altitude and latitude/longitude, OpenStreetMap streets and buildings, official districts, sectors and cells, your own saved places, and flags for partners with a flyover tour.

Author: Elies Bazine

## Use it

Open `index.html` in a browser, or serve the repository with GitHub Pages (Settings, Pages, deploy from the `main` branch, root folder). It is a single self-contained file and needs an internet connection for map tiles.

## What is on the map

- 3D terrain with altitude colours, contour lines, hillshade and a latitude/longitude grid; Mount Jali, Mount Kigali, Rebero and the city centre are labelled.
- Districts, sectors and cells; tap anywhere for altitude, coordinates and the area it falls in.
- **My places:** import from a Google Maps export (CSV, GeoJSON, KML) or add places by hand. They are stored in your browser only.
- **Partners:** flags with logos, a flyover tour, and Sida's active contributions to Rwanda from IATI (snapshot 24 Nov 2026), each linked to openaid.se. Flag positions are approximate, placed from published street addresses.
- A Swedish flag at the Embassy of Sweden, Aurore House, Kacyiru.

## Data and credits

- Map data: OpenStreetMap contributors, served by OpenFreeMap (liberty style)
- Terrain: AWS Terrain Tiles (SRTM); satellite view: Esri World Imagery
- Boundaries: geoBoundaries / Open Data Rwanda (CC BY 4.0)
- Aid data: Sida's IATI publication via the IATI datastore (datastore.iati.cloud)
- Built with MapLibre GL JS and maplibre-contour
