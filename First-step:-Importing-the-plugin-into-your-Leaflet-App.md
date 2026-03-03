# Getting started

## Leaflet 2.x

After you instantiate the leaflet Map, you will hold the "map" object.

```javascript
const map = new Map('map')
```

After that you need to import the Better File Layer (BFL) plugin via CDN or NPM, like this:

`import` if you already downloaded via NPM:
```javascript
import { BetterFileLayer } from "leaflet-better-filelayer";
```

Or via CDN, importing using HTML tags:

```html
<!-- Leaflet BetterFileLayer version 2.0.0 -->
    <head>
        <link rel="stylesheet" href="https://unpkg.com/leaflet-better-filelayer@2.0.0/dist/leaflet.betterfilelayer.css" crossorigin="anonymous" referrerpolicy="no-referrer">
    </head>

    <script type="importmap">
        {
            "imports": {
                "leaflet": "https://unpkg.com/leaflet@2.0.0-alpha.1/dist/leaflet.js",
                "leaflet-better-filelayer": "https://unpkg.com/leaflet-better-filelayer@2.0.0/dist/leaflet.betterfilelayer.js"
            }
        }
    </script>
```

Now, you can append the BFL plugin to your map object:

```javascript
// Using default options
const bfl = new BetterFileLayer()

map.addControl(bfl);
```

If you want to customize, you can use these options:

```javascript
// BetterFileLayerControlOptions type:

/**
* Control position.
*/
position: ControlPosition;

/**
* Maximum file size in kilobytes.
*/
fileSizeLimit: number;

/**
* Function used with GeoJSON. See Leaflet docs.
*/
style: (feature: Feature) => PathOptions;

/**
* Function used with GeoJSON. See Leaflet docs.
*/
onEachFeature: (feature: Feature, layer: Layer) => void;

/**
* Layer used to Load the data. Custom Layers must be Type of GeoJSON.
*/
layer: GeoJSON;

/**
* Supported extensions by HTML File Input.
*/
extensions: SupportedExtensions[];

/**
* CSV options. See csv2geojson to see options.
*/
csvOptions: {
    delimiter: string;
    latfield: string;
    lonfield: string;
};

/**
* Polyline options. See @mapbox/polyline to see options.
*/
polylineOptions: {
    precision: number;
};

/**
* Control button text.
*/
text: {
    title: string;
};
/**
* (Optional) Custom External button. Must be input element of type file.
*/
button?: HTMLInputElement;

/**
* Enable or disable layer autoload. If true the plugin will
* create the layer, add into map and send it via bfl:layerloaded event.
* If false the plugin will only create the layer and send it via event.
*/
addOnMap: boolean;
```

After adding all the options you want to customize, instantiate with your options:

```javascript
const options = { position: 'topright', fileSizeLimit: 1024 * 20, text: { title: "Upload Layers" } };

const bfl = new BetterFileLayer(options);

map.addControl(bfl);
```

## For Leaflet 1.x

After you instantiate the leaflet Map, you will hold the "map" object.

```javascript 
const map = L.map('map')
```

After that you need to import the Better File Layer (BFL) plugin via CDN or NPM:

```commandline
npm install leaflet-better-filelayer@1.0.1
```

`import` if you already downloaded via NPM:
```javascript
import "leaflet-better-filelayer";
```

Or via CDN, importing using HTML tags:
```html
<!-- Leaflet BetterFileLayer version 1.0.1 -->

    <script type="application/javascript"
            src="https://unpkg.com/leaflet-better-filelayer@1.0.1/dist/leaflet.betterfilelayer.min.js"
            crossorigin="anonymous"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet-better-filelayer@1.0.1/dist/leaflet.betterfilelayer.css"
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
