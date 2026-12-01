# Walking to heat relief in Phoenix and Tempe

A cooling site can be close on a map and still be hard to reach before closing. This project compares walking routes and arrival times for a set of intersections and heat-relief destinations. The Tempe examples start near Broadway Road and Dorsey Lane.

![Preview of the site](phoenix-tempe-heat-relief-preview.gif)

## Try the map

Clone or download this repository and open [index.html](index.html) in a browser. The map and sample trips work offline.

1. Start with **A visit that fits** and **Too little time left**. The Tempe trip stays the same while the walking speed changes.
2. Switch to Phoenix or choose a different start and destination using the menus or numbered map points.
3. Pick a departure time and, where available, compare the shortest modeled walk with an alternative. **Fit route** zooms to the selected walk.

## How it works

The project represents streets and paths as a walking network. The map uses saved routes to estimate distance and walking time, then checks whether the selected visit fits within the site's listed hours. The source data include OpenStreetMap paths, city map layers, and historical heat-relief listings. Phoenix street references are approximate.

The examples use historical hours and assume a constant walking speed. Route times leave out crossing delays. The map estimates access under these assumptions, with no measurement of how hot the walk feels or confirmation of current service.

## Data files

- [Sample points](data/sample_points.geojson) contains the starts and destinations shown on the map.
- [Walking routes](data/walking_routes.geojson) contains both route options where available. Filter the `part` column to distinguish the modeled walk from the assumed final connection to a facility.
- [Route distances](data/route_distances.csv) has one row per route option, with the walking-network distance, final connection length, and total in miles.

Open either GeoJSON file in QGIS to inspect the geometry, or open the CSV in a spreadsheet. The routes come from the [Phoenix street-study layer](https://maps.phoenix.gov/pub/rest/services/Public/STR_ShadeStudies/MapServer/1) and the Tempe OpenStreetMap extract. Facility points and historical hours draw on the [regional Heat Relief Network](https://services1.arcgis.com/MdyCMZnX1raZ7TS3/ArcGIS/rest/services/HRN_Public_view/FeatureServer/0) and city listings.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL.
