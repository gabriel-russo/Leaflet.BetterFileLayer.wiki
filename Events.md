# Events

## For Leaflet 1.x and 2.x

All the events are propagated to the `map` object, so you can start a listener like:

```javascript
map.on("bfl:layerloaded", ({fileName}) => {
    console.log(`Yay! my layer ${fileName} was successful added to the map canvas!!`);
});
```

**Remember that you don't need to do anything, the layer will add itself into map (only if addOnMap is not false).**

### All available events

| Event Name                   | Event type                    | Description                                                                                                          |
|------------------------------|-------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `bfl:layerloaded`            | LayerLoadedEventHandler       | Event fired when the data is successfully loaded on map.                                                             |
| `bfl:layerloaderror`         | LayerLoadErrorEventHandler    | Event fired when the loader fails to load your file.                                                                 |
| `bfl:filenotsupported`       | FileNotSupportedEventHandler  | Event fired when the loader does not support the file type of your uploaded file.                                    |
| `bfl:layerisempty`           | LayerIsEmptyEventHandler      | Event fired when the layer has no features to display.                                                               |
| `bfl:filesizelimit`          | FileSizeLimitEventHandler     | Event fired when the file's size exceeds the file size limit (fileSizeLimit option).                                 |

### Event Handler types

#### LayerLoadedEventHandler

Object structure:

- layer: GeoJSON;
- fileName: string;
- fileExtension: string;
- fileSize: number;
- fileType: string;
- fileLastModified: Date;
- fileUploadDate: Date;


#### LayerLoadErrorEventHandler

Object structure:

- fileName: string;
- fileExtension: string;
- exception: Error;
- message: string;

#### FileNotSupportedEventHandler

Object structure:

- fileName: string;
- fileExtension: string;
- supportedExtensions: string[];

#### LayerIsEmptyEventHandler

Object structure:

- fileName: string;
- fileExtension: string;
- fileSize: number;

#### FileSizeLimitEventHandler

Object structure:

- fileName: string;
- fileExtension: string;
- fileSize: number;
- maxFileSize: number;

### Example for Leaflet 2.x

```javascript
import { BetterFileLayer } from "leaflet-better-filelayer";

const bfl = new BetterFileLayer({ fileSizeLimit: 1024 });

map.addControl(bfl);

map.on("bfl:filesizelimit", ({fileName, fileSize, maxFileSize}) => {
    alert(`The file ${fileName} size is ${fileSize}. The maximum file size permitted is ${maxFileSize} Kb.`);
});

map.on("bfl:layerloaded", ({layer, fileName}) => {
    map.fitBounds(layer.getBounds());
});

map.on("bfl:layerloaderror", (ev) => {
    alert(`Error to load the layer ${ev.fileName}!. `);
});
```
