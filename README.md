# Natural hazard web maps

Interactive maps for course 2205479 Geoinformatics for Natural Hazard Management, by Thanakrit Somrit (6641005022).

| Folder | Assignment |
|---|---|
| `as3-lake-shrinkage/` | AS3 Drought: lake shrinkage story map on a 3D globe (`flat.html` is the 2D version) |
| `as8a-christchurch-earthquakes/` | AS8A Earthquakes in an underground local scene, Christchurch |
| `as9-grenada-landslides/` | AS9 Buildings at risk of landslides, Grenada |
| `as10-china-weather/` | AS10 Real-time weather map, China |

The pages are static HTML and run on GitHub Pages with no build step.

## Data sources

- **AS3:** Esri World Imagery Wayback; NASA Blue Marble; USGS water level data for Great Salt Lake (site 10010000).
- **AS8A:** Christchurch imagery from LINZ (CC BY 4.0); USGS earthquake catalogue; GeoNet / GNS Science earthquake catalogue (CC BY 4.0); elevation from AWS Terrain Tiles; Learn ArcGIS lesson layers.
- **AS9:** Learn ArcGIS "Identify infrastructure at risk of landslides" lesson package: aerial imagery and lidar elevation from the Government of Grenada, land use from Sentinel-2, and soil types from the Grenada Ministry of Agriculture.
- **AS10:** NOAA Aviation Weather Center METAR reports; Esri World Countries (Generalized).

Libraries: three.js, d3 and Leaflet.
