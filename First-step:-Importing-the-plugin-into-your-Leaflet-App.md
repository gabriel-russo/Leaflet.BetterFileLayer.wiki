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

If you are an oneliner person, just import as a map option: 

```javascript
const map = L.map('map', { betterFileLayerControl: true })
```

And thats it.
