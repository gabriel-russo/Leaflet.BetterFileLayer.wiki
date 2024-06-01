# Getting started

After you instantiate the leaflet Map, you will hold the "map" object.

```javascript 
const map = L.map('map')
```

After that you need to import the Better File Layer (BFL) plugin via CDN or NPM, like this:

`import` if you already downloaded via NPM:
```javascript
import "leaflet-better-filelayer";
```

Or via CDN, importing using HTML tags:
```html
<!-- Leaflet BetterFileLayer version 0.1.1 -->

    <script type="application/javascript"
            src="https://unpkg.com/leaflet-better-filelayer@0.1.1/dist/leaflet.betterfilelayer.min.js"
            crossorigin="anonymous"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet-better-filelayer@0.1.1/dist/leaflet.betterfilelayer.css"
          crossorigin="anonymous" referrerpolicy="no-referrer">
```

Now, you can append the BFL plugin to your map object:

```javascript
// No need for "new" keyword because betterFileLayer() is a constructor.
L.Control.betterFileLayer().addTo(map);
```

If you want to customize, you can use the options:

```javascript
const options = {
  position: 'topleft', // Leaflet control position
  fileSizeLimit: 1024, // File size limit in kb (default: 1024 kb)
  style: () => {}, // Overwrite the default BFL GeoJSON style function
  onEachFeature: () => {}, // Overwrite the default BFL GeoJSON onEachFeature function
  layer: L.customLayer, // If you want a custom layer to be used (must be a GeoJSON class inheritance)
  // Restrict accepted file formats (default: .gpx, .kml, .kmz, .geojson, .json, .csv, .topojson, .wkt, .shp, .shx, .prj, .dbf, .zip)
  formats:['.geojson', '.kml', '.gpx'],
  importOptions: { // Some file types may have import options, for now, just csv is documented
    csv: {
      delimiter: ';',
      latfield: 'LAT',
      lonfield: 'LONG',
    },
  },
  text: { // If you need translate
    title: "Import a layer", // Plugin Button Text
  },
};
```
After adding all the options you want to customize, like this:
```javascript
const options = { position: 'topright' }
```

Instantiate with your options:

```javascript
L.Control.betterFileLayer(options).addTo(map);
```


If you are an oneliner person and don't need options, just import as a map option: 

```javascript
const map = L.map('map', { betterFileLayerControl: true })
```
