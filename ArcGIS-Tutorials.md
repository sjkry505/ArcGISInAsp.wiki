# ArcGIS 介紹

## 開始使用ArcGIS Javascript

在Html頁面引入ArcGIS

```
<link rel="stylesheet" href="https://js.arcgis.com/4.15/esri/css/main.css">
<script src="https://js.arcgis.com/4.15/"></script>
```

建立地圖 — 分為2D與3D地圖，以2D地圖為主

1. 引入需要的套件，使用require引入

```javascript
  require(["esri/Map","esri/views/MapView"], function(Map, MapView) {});
```

2. 建立地圖物件，`basemap`有`topo`、`streets`、`satellite`等多種種類可以使用

```javascript
var map = new Map({
    basemap: "topo-vector"
});
```

3. 在網頁中加入地圖，`container`為地圖要顯示的位置，`map`為自己定義的`Map`物件，`center`為地圖中心的經緯度，`zoom`為地圖的LOD(the level of details)

```javascript
var view = new MapView({
    container: "viewDiv",
    map: map,
    center: [-118.80500, 34.02700], // longitude, latitude
    zoom: 13
});
```

## 不同的basemap切換

1. 新增引入`BasemapToggle`(兩種地圖切換)或`BasemapGallery`(多種地圖切換)

```javascript
// 兩種地圖切換
require(["esri/Map",
    "esri/views/MapView",
    "esri/widgets/BasemapToggle"], 
    function(Map, MapView, BasemapToggle) {})
// 多種地圖切換
require([
    "esri/Map",
    "esri/views/MapView",
    "esri/widgets/BasemapGallery"
    ], function(Map, MapView, BasemapGallery) {})
```

2. 建立`BasemapToggle`或`BasemapGallery`物件，並用`view.ui.add()`加入切換視窗

```javascript
// 兩種地圖切換

// nextBasemap: 設定切換的地圖種類
var basemapToggle = new BasemapToggle({
    view: view,
    nextBasemap: "satellite"
});
// 在圖片中加入切換列表
view.ui.add(basemapToggle, "bottom-right");
// 多種地圖切換

var basemapGallery = new BasemapGallery({
    view: view,
    // 從 http://www.arcgis.com 引入地圖資源
    source: {
        portal: {
            url: "http://www.arcgis.com",
            // 設為 true => 地圖會載入 vector tile basemap group
            // 設為 false => 地圖會載入 raster tile basemap group
            useVectorBasemaps: true,
        },
    } 
});

view.ui.add(basemapGallery, "top-right");
```

## 在地圖中加入Feature Layer

1. 新增引入`FeatureLayer`

```javascript
require([
    "esri/Map",
    "esri/views/MapView",
    "esri/layers/FeatureLayer"
    ], function(Map, MapView, FeatureLayer) {})
```

2. 建立`FeatureLayer`物件，並加入地圖中

```javascript
// 使用url載入線上資源
var trailheadsLayer = new FeatureLayer({
    // 可以使用Source來接受自訂的標記點、線條、圖案
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trailheads/FeatureServer/0"
});

map.add(trailheadsLayer);
```

## 在地圖中加入座標點

1. 分為兩種方式，一種為直接加入，另一種為使用`GraphicsLayer`

直接在地圖中加入的方式：AddMaker

```javascript
view.graphics.add({
  symbol: {
    type: "simple-marker",
    color: "cyan"
  },
  geometry: {
     type: "point",
     longitude: -117.1490,
     latitude: 32.7353   
  }
});
```

使用`GraphicsLayer`：GraphicLayer

```javascript
// 需要引入 "esri/Graphic"、"esri/layers/GraphicsLayer"
// 建立Maker
var pointGraphic = new Graphic({
    geometry: {
        type: "point",
        longitude: -117.1490,
        latitude: 32.7353  
    },
    symbol: {
        type: "simple-marker",
        color: "cyan"
    }
});
// 建立GraphicsLayer
var layer = new GraphicsLayer({
    // 接受Graphic物件的陣列
    graphics: [pointGraphic]
});

map.add(layer);
```

直接加入的好處是可以減少程式碼的數量，但當Maker數量多時，使用`GraphicsLayer`可以較快完成

## 自訂座標點的樣式 - AddCustomMaker

```
// 要自訂座標點的樣式，可以在symbel裡設定
// 使用 Esri Icon Font
view.graphics.add({
    symbol: {
        type: "text",
        color: "#7A003C",
        text: "\ue61d", // esri-icon-map-pin
        font: {
            size: 30,
            family: "CalciteWebCoreIcons"
        }
    },
    geometry: {
        type: "point",
        longitude: -117.1490,
        latitude: 32.7353   
    }
});
// 使用網路上的Png檔案
view.graphics.add({
    symbol: {
        type: "picture-marker",  // autocasts as new PictureMarkerSymbol()
        url: "https://static.arcgis.com/images/Symbols/Shapes/BlackStarLargeB.png",
        width: "24px",
        height: "24px"
    },
    geometry: {
        type: "point",
        longitude: -117.1490,
        latitude: 32.7343  
    }
});
```

## 使用自訂的`FeatureLayer` - CustomFeatureLayer

1. 新增引入`Graphic`

```javascript
require([
    "esri/Map",
    "esri/views/MapView",
    "esri/layers/FeatureLayer",
    "esri/Graphic"
    ],function(Map, MapView,FeatureLayer,Graphic) {})
```

2. 建立Maker與FeatureLayer

```javascript
// 建立source來源的陣列
var features = [
    new Graphic({
        geometry: {
            type: "point",
            longitude: 120.641186,
            latitude: 24.165084
        }
    })
];

// 建立FeatureLayer
var layer = new FeatureLayer({
    source: features,
    objectIdField: "ObjectID",
});

map.add(layer);
```

## `FeatureLayer`的定位點標籤 - CustomFeatureLayerLabel

```javascript
// 建立標籤的屬性
var trailheadsLabels = {
    symbol: {
        type: "text",
        color: "#000000",
        haloColor: "#5E8D74",
        haloSize: "0px",
        font: {
            size: "12px",
            family: "Noto Sans",
            style: "italic",
            weight: "normal"
        },
    },
    labelPlacement: "below-center",
    labelExpressionInfo: {
        value: "Hello"
    },
};

// 使用  FeatureLayer中的labelingInfo設定加上標籤
var layer = new FeatureLayer({
    source: features,
    objectIdField: "ObjectID",
    labelingInfo: [trailheadsLabels]
});
```

