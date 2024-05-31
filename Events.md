All the events are propagated to the `map` object, so you can start a listener like:

```javascript
map.on("bfl:layerloaded", () => {
    console.log("Yay! my layer was successful added to the map canvas!!")
});

```

**Remember that you don't need to do anything, the layer will add itself into map. Your only job is to add event listeners to add more Visibility of System Status**

So, i will describe every event with examples.

Here's the tldr table:

| Event Name                   | Returns               | Description                                                                                                          |
|------------------------------|--------------------|----------------------------------------------------------------------------------------------------------------------|
| `bfl:layerloaded`            | { layer: L.Layer } | Event fired when the data is sucessfuly loaded on map. It returns the layer reference                                |
| `bfl:layerloaderror`         | { layer: string }  | Event fired when the loader fails to load your file. It returns the name of the file                                 |
| `bfl:filenotsupported`       | { layer: string }  | Event fired when the loader does not support the file type of your file. It returns the name of the file             |
| `bfl:layerisempty`         | { layer: string }  | Event fired when the layer haven't any features. It returns the name of the file                                     |
| `bfl:filesizelimit`         | { layer: string }  | Event fired when the file's size exceeds the file size limit (fileSizeLimit option). It returns the name of the file |

## Event `bfl:layerloaded`:

Right after the layer is successfully loaded into map, the plugin will fire this event.

Here's the block of code in the source code that make it happens: 

```javascript
const addedLayer = layer.addTo(this._map);

this._map.fitBounds(layer.getBounds());

this._map.fire("bfl:layerloaded", { layer: addedLayer }, this);
```

To add an event listener do:

```javascript
map.on("bfl:layerloaded", ({layer}) => {
    console.log("My layer was successfully loaded, heres the layer object: ", layer);
});
```

## Event `bfl:layerloaderror`

For any reason your layer was not loaded. It can be corrupted, or not a valid geometry... It will catch the error and throw the layer name that failed.

Here's the block of code in the source code that make it happen:

```javascript
catch (err) {
    this._map.fire("bfl:layerloaderror", { layer: file.name }, this);
}
```

To add an event listener do:

```javascript
map.on("bfl:layerloaderror", ({layer}) => {
    console.log("Ops! Your file have an error!, please check it. File name: ", layer);          
});
```

## Event `bfl:filenotsupported`

It's self explanatory, the user uploaded a file that it's not supported by the plugin. Like `.gpkg`.

The source code is just an if not in supported list, i will say less. 
 
To add an event listener do:

```javascript
map.on("bfl:filenotsupported", ({layer}) => {
    console.log("Your file type is not supported!, the list are: geojson, json, kml, kmz, topojson, wkt, csv, polyline, gpx, (.shp, .shx, .prj, .dbf), or zip with (.shp, .shx, .prj, .dbf) inside")
});
```

## Event `bfl:layerisempty`

The user uploaded a file with no features inside. What you can do? throw an error message.

Here's the block of code in the source code that make it happen:

```javascript
if (!layer.getLayers().length) {
    this._map.fire("bfl:layerisempty", { layer: file.name }, this);
    continue;
}
```
To add an event listener do:

```javascript
map.on("bfl:layerisempty", ({layer}) => {
    console.log("Your uploaded layer do not have any features inside, please check it. Layer: ", layer)          
});
```

## Event `bfl:filesizelimit`

The user uploaded a file that is bigger than the file size limit you described in the options file. If you don't put anything, it will be 1024 KB, or 1MB.

Here's the block of code in the source code that make it happen:

```javascript
if (bytesToKilobytes(file.size) > this.options.fileSizeLimit) {
    this._map.fire("bfl:filesizelimit", { layer: file.name }, this);
    continue;
}
```

To add an event listener do:

```javascript
map.on("bfl:filesizelimit", ({file}) => {
    console.log("Your file is too big! Please, the file have to be bellow 1 Megabyte.");          
});
```
