# Welcome to the Leaflet.BetterFileLayer wiki!

**Leaflet.BetterFileLayer** is a plugin designed to make client-side file loading in **Leaflet** simple, flexible, and
reliable. Its main goal is to provide a better user experience when importing geospatial data directly into the browser,
without requiring a server-side conversion step.

The plugin focuses on:

* Easy file loading via file input or drag-and-drop
* Client-side parsing of common GIS vector formats
* Instant visualization on the map
* Seamless integration with existing Leaflet layers and workflows

It is especially useful for applications where users need to quickly preview, validate, or interact with spatial datasets
in a lightweight web environment.

## Supported Formats

Leaflet.BetterFileLayer supports common vector formats that can be parsed directly in the browser:

* [GeoJSON](http://geojson.org/)(via [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON))
* [JSON](http://geojson.org/)(Using the GeoJSON structure)
* [CSV](http://en.wikipedia.org/wiki/Comma-separated_values)(via [csv2geojson](https://github.com/mapbox/csv2geojson))
* [GPX](https://wiki.openstreetmap.org/wiki/GPX)(via [togeojson](https://github.com/mapbox/togeojson))
* [KML](https://developers.google.com/kml/documentation/)(via [togeojson](https://github.com/mapbox/togeojson))
* [KMZ](https://developers.google.com/kml/documentation/kmzarchives)(via [zip.js](https://github.com/gildas-lormeau/zip.js/) + [togeojson](https://github.com/mapbox/togeojson))
* [WKT](http://en.wikipedia.org/wiki/Well-known_text)(via [wellknown](https://github.com/mapbox/wellknown))
* [TopoJSON](https://github.com/mbostock/topojson)(via [topojson-client](https://github.com/topojson/topojson-client))
* [Encoded Polylines](https://developers.google.com/maps/documentation/utilities/polylinealgorithm) (via [polyline](https://github.com/mapbox/polyline))
* [Shapefile](https://en.wikipedia.org/wiki/Shapefile)(via [shpjs](https://github.com/calvinmetcalf/shapefile-js/tree/gh-pages)) (zipped or separate files)

## Important: How Shapefile Uploads Work

Unlike single-file formats such as GeoJSON or KML, a **Shapefile is not a single file**. It is a collection of related files that must be used together.

At minimum, a valid Shapefile requires:

* `.shp` — geometry
* `.shx` — shape index
* `.dbf` — attribute table

Other optional but common files include:

* `.prj` — projection definition
* `.cpg` — character encoding

### Why All Components Must Be Selected

In desktop GIS software like **QGIS**, users typically select only the `.shp` file. QGIS automatically detects and loads the associated `.shx`, `.dbf`,
and other companion files from the same directory.

However, **web browsers do not have access to the user’s file system directory structure** for security reasons. When using an `<input type="file">`,
the browser only provides access to the files explicitly selected by the user.

So, When uploading a Shapefile in the browser, you must select **all required components at the same time** (.shp, .shx, .dbf, etc.). If only the `.shp`
file is selected, the plugin cannot access the associated files and the import will fail or result in incomplete data.

## Design Philosophy

Leaflet.BetterFileLayer aims to stay close to the realities of the browser environment while providing a developer-friendly and user-friendly experience.
It does not attempt to replicate desktop GIS behavior exactly, but instead provides a clear and robust way to handle spatial file uploads within the constraints
of web security and client-side processing.

If you have suggestions, improvements, or use cases to share, contributions are welcome!
