# 專案用到的相關Layer

## MapImageLayer

MapImageLayer是由server處理，而不是client，它的標示點以圖片取代feature，MapImageLayer可以根據請求在server端動態生成，也可以定義不同的sublayer，並透過程式修改sublayer中的相關屬性

## TileLayer

TileLayer是使用 ArcGIS Server REST API的公開緩存地圖服務，它產生標示點的方式是從緩存中取得，而不是動態渲染圖片，圖層渲染的速度比MapImageLayer快

## MapImageLayer 與 TileLayer 的差異

MapImageLayer因為可以定義多個sublayer，並且可以透過程式進行屬性修改與新增，客製化比較容易；而TileLayer的Sublayer為`readonly`，所以不能透過程式進行修改，但在標示點的渲染速度方面比MapImageLayer快

## WMSLayer

WMSLayer可以用來建立基於OGC Web Map Services (WMS)的圖層

## WebTileLayer

WebTileLayer的功用在於提供一個簡單的方法讓使用者可以在地圖上加入非non-ArcGIS Server的圖層

## WMTSLayer

WMTSLayer可以用來建立基於OGC Web Map Services (WMTS)的圖層

# 專案用到的其他資源

## urlUtils

urlUtils中的addProxyRule()方法有proxyUrl與urlPrefix兩個屬性，proxyUrl是設定proxy的Url，urlPrefix是設定允許通過proxy的網域名稱

