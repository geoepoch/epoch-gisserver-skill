# 消费瓦片与 3D 服务（TMS / WMTS / C3D / CTS / S4D）

这些服务走统一入口 `/gisserver/<type>server/{serviceName}/...`。路径中 `/{serviceName}` 之后的部分是该服务内部各自处理的子路径。

---

<a id="tms"></a>
## TMS

前缀：`/gisserver/tmsserver/{serviceName}`

同一个前缀**同时**提供原生 TMS 接口、TileJSON 与 WMTS：凡不是 WMTS 请求的，都按 TMS 处理。

### 子路径一览

| 路径（`/{serviceName}` 之后） | 响应 |
|------|------|
| `""`、`/`、`/tile.xml`、`/tilemapresource.xml` | TMS TileMap XML（`text/xml; charset=utf-8`） |
| `/tilejson.json` | TileJSON（`application/json; charset=utf-8`） |
| `/layers` | 图层信息 JSON（无图层元数据时 404） |
| `/styles` | 样式规则 JSON（仅 EDP 资源，否则 404） |
| 其它 | 按路径模板匹配为**瓦片** |

### TileMap XML

根元素 `<TileMap version tilemapservice>`，含 `<Title>`、`<Abstract>`、`<SRS>`、`<BoundingBox CRS minx miny maxx maxy>`、`<Origin x y>`、`<TileFormat width height extension mime-type>`、`<TileSets profile pathTemplate direction>`（内含各 `<TileSet href order units-per-pixel>`）。

### 瓦片 URL

瓦片定位依赖 `<TileSets pathTemplate>`（常见如 `${LEVEL}/${X}/${Y}`）。规范 URL：

```
GET /tmsserver/{serviceName}/{LEVEL}/{X}/{Y}.{ext}
```

- `{ext}` 来自瓦片格式的扩展名（`png`/`jpeg`/`gif` 等）。
- 若服务支持多格式（`.json`/`.mvt`）：`.json` → GeoJSON；`.mvt` → `application/vnd.mapbox-vector-tile`（矢量）；否则栅格 `image/png`。
- **`?scheme=xyz`**：切换 Y 轴行号约定，见下节。

### TMS 与 XYZ 的行号差异（`scheme=xyz`）

默认（不带 `scheme`）按 **TMS** 约定取瓦片；带 `scheme=xyz` 按 **XYZ**（Google/slippy）约定。两者只差 **Y 轴（行号）的原点方向**，X 轴完全一致：

| | 默认（TMS） | `scheme=xyz` |
|---|---|---|
| Y 轴原点 | 左下（南） | 左上（北） |
| 行号取值 | 路径里的 `y` 原样使用 | 服务端翻转：`y' = 2^level − 1 − y` |
| 适用客户端 | 原生 TMS（如 gdal2tiles 产物） | Google/OSM/Mapbox/Leaflet/OpenLayers 的 `{z}/{x}/{y}` 模板 |

同一张瓦片在两种约定下的行号之和恒为 `2^level − 1`。示例：level 1 的北半球一行，XYZ 为 `y=0`，TMS 为 `y=1`。因此用 `{z}/{x}/{y}` 模板的客户端必须带 `?scheme=xyz`，否则南北颠倒；用原生 TMS 规则生成的切片源则不加该参数（按 [TileJSON](#tilejson) 接入时模板已自带）。

### 响应头 / 内容类型

- `Content-Type` 取自瓦片格式的 mime-type；当瓦片 mime **以 `mvt` 结尾**（如 `application/mvt`，MBTiles 矢量瓦片）时追加 `Content-Encoding: gzip`；`application/vnd.mapbox-vector-tile` 不带 gzip。
- 携带 `Content-Length`、`Last-Modified`、`ETag: "tag-<len>"`；支持 `If-None-Match` → **304**（`If-Modified-Since` 仅在切片加速 / ArcGIS 取瓦片路径生效）。缺失瓦片 → 404。

<a id="tilejson"></a>
### TileJSON（瓦片集元数据）

TMS 服务的瓦片集元数据文档（非独立服务），路径 `/tmsserver/{serviceName}/tilejson.json` → `application/json; charset=utf-8`：

| 字段 | 含义 |
|------|------|
| `tilejson` | `"2.1.0"` |
| `name` / `description` | 瓦片集标题 / 摘要 |
| `version` | `"1.0.0"` |
| `scheme` | `"xyz"` |
| `format` | 如 `png`、`jpeg` |
| `tiles` | URL 模板数组（`${LEVEL}→{z}`、`${X}→{x}`、`${Y}→{y}`，附 `?scheme=xyz`） |
| `minzoom` / `maxzoom` | 最小 / 最大层级 |
| `bounds` | `[minx,miny,maxx,maxy]`（重投影到 EPSG:4326） |
| `projection` | `"EPSG:4326"` |
| `available` | 逐级瓦片范围 `TileRange[startX,startY,endX,endY]` |

该文档固定按 `xyz` 方案输出：`scheme` 为 `"xyz"`（Y 轴原点在左上），`tiles` 模板因此附带 `?scheme=xyz`，客户端取瓦片时须保留此参数；`available` 中的行号也已按 XYZ 约定翻转。可整体喂给 OpenLayers / Mapbox GL / Leaflet 等的 TileJSON 图层，无需自行处理行号。

### ArcGIS 兼容瓦片入口（可选）

当服务启用了切片目录加速时，也可通过 ArcGIS 风格路径取瓦片：

```
GET /rest/services/{serviceName}/MapServer/tile/{z}/{y}/{x}
```

注意顺序为 **z / y / x**，`Cache-Control: max-age=60`。该加速默认关闭，是否可用以实际部署为准。此处 `{y}` 直接映射磁盘切片，即 **TMS 行号（0 为最南一行）**，不接受 `?scheme=xyz`；用 `{z}/{x}/{y}` 模板的客户端需自行换算行号。

---

<a id="wmts"></a>
## WMTS

复用 TMS 入口：`/gisserver/tmsserver/{serviceName}/...`。当 `SERVICE=WMTS` 且提供 `REQUEST` 时按 WMTS 处理，否则回退 TMS。

### 能力文档

- KVP：`GET /tmsserver/{name}?SERVICE=WMTS&REQUEST=GetCapabilities`
- RESTful：`GET /tmsserver/{name}/1.0.0/WMTSCapabilities.xml`

响应 `text/xml; charset=utf-8`，WMTS **1.0.0**（命名空间 `http://www.opengis.net/wmts/1.0`），`Cache-Control: max-age=600`（服务配置了 Cascade 时不设置该头）。包含 `ows:ServiceIdentification`、`ows:OperationsMetadata`（`GetCapabilities`、`GetTile`，仅 KVP 编码）、`Contents/Layer`（含 `TileMatrixSetLink` 与逐级 `TileMatrixSetLimits`）、`TileMatrixSet`（逐级 `TileMatrix`）。

TileMatrixSet 坐标系由服务配置决定：
- `global-geodetic` → `urn:ogc:def:crs:EPSG::4326`（经纬度）
- `global-mercator` → `urn:ogc:def:crs:EPSG::3857`（Web 墨卡托）

### 取瓦片

`GET /tmsserver/{name}?SERVICE=WMTS&REQUEST=GetTile&TILEMATRIX={level}&TILEROW={row}&TILECOL={col}`

| 参数 | 必填 | 说明 |
|------|------|------|
| `SERVICE` | 是 | `WMTS` |
| `REQUEST` | 是 | `GetTile`（大小写敏感：`GetTile`） |
| `TILEMATRIX` | 是 | 层级 |
| `TILEROW` | 是 | 行号。WMTS 行号原点在上（北）；当服务 `inverse`（由 TileSets `direction` 决定）时服务端自动翻转以匹配 TMS 存储。该翻转独立于 TMS 路径的 `?scheme=xyz`，WMTS 不接受 `scheme` 参数 |
| `TILECOL` | 是 | 列号 |

响应为瓦片二进制，Content-Type 同 TMS。

> **不支持 `GetFeatureInfo`**。`VERSION`/`LAYER`/`STYLE`/`TILEMATRIXSET`/`FORMAT` 仅出现在能力文档中，取瓦片时不做强校验。

---

<a id="c3d"></a>
## C3D（3D Tiles）

前缀：`/gisserver/c3dserver/{serviceName}`

支持的前缀修饰（位于 `/{serviceName}` 之后、目标路径之前）：

- `/roi/{x1,y1,x2,y2,...}/...`：按 ROI 多边形过滤（坐标逗号分隔）。
- `/id/{id1,id2,...}/...`：按要素 ID 过滤。

### 子路径

| 路径 | 响应 |
|------|------|
| `""`、`/`、`/tileset.json`、`/tiles.json` | **根 3D Tiles tileset JSON**（`application/json; charset=utf-8`）。可选 `?factor=<double>` 缩放所有 `geometricError`；查询串透传到子内容 URL **仅当该切片带 BatchTable 链接时**（`.c3d/.c3d2/.pkg` 且配置了 Link）；目录 / zip / VFS / MongoDB 等普通切片不转发 |
| 其它路径 | 瓦片 / 资源二进制（mime 由资源决定） |

### 瓦片内容类型（取决于数据源）

| 数据源 | 瓦片 Content-Type |
|------|------|
| `.pkg` | `application/octet-stream`；`tileset.json` → `application/json` |
| `.c3d` / `.c3d2` | b3dm `application/cmpt-octet-stream`；`.gltf` → `application/octet-stream`；tileset → `application/json` |
| 目录 / zip / 文件夹 / MongoDB | 由内容决定 |

> 仅根 `tileset.json`（`/`、`/tileset.json`、`/tiles.json`）为 `application/json`；子路径中的 tileset 资源 Content-Type 视实现而定。

响应头：`Last-Modified`、`Cache-Control: no-cache`、`Content-Type`、`Content-Length`；缺失 → 404；支持 `If-Modified-Since` → 304。

支持的数据类型（`datatype`）：`KML`、`OBJ`、`GLTF`、`SHP`、`GEOJSON`、`CITYJSON`、`IFC`、`DAE`、`OSG`、`LAS`、`PLY`。

---

<a id="cts"></a>
## CTS（地形 / 高程）

前缀：`/gisserver/ctsserver/{serviceName}`

CTS 复用 TMS 入口，继承 TileMap XML（`/tile.xml`/`/tilemapresource.xml`）、`/tilejson.json` 与路径模板瓦片；`/layers`、`/styles` 虽被路由，但 CTS 无对应元数据，均返回 **404**；亦不提供 WMTS 能力文档。此外额外提供：

| 路径 | 响应 |
|------|------|
| `/layer.json` | **Cesium 地形 `layer.json`**（`application/json`）。后端为直接 heightmap 时用其 JSON；为 TileJSON 资源时序列化 TileJSON；否则以 `format="quantized-mesh-1.0"` 生成 |
| 其它 | 回退 TMS 瓦片处理 |

地形瓦片通常为 `application/octet-stream`（直接 heightmap 时**不设置** Content-Type）；`layer.json` 的 `format` 为 `quantized-mesh-1.0`。缺块返回空白高程块。

> 直接 heightmap 时输出的 `layer.json` 声明 `scheme: "tms"`、`tiles` 为 `{z}/{x}/{y}.terrain`（不含 `?scheme=xyz`），即按 TMS 行号取瓦片，与 TMS 默认约定一致。

---

<a id="s4d"></a>
## S4D（时序 3D / 地形分析）

前缀：`/gisserver/s4dserver/{serviceName}`

数据按日期存放为子目录（OSGB 或 B3DM）。可选日期段 `/{yyyy-MM-dd}/` 选择时间切片；缺省时 `/3dtiles` 用最新、`/dem` 与 `/analysis` 用最早（basic）。

所有分析类响应使用统一 JSON 包装 `{code,msg,data}`，Content-Type `application/json`。

### 子路径

| 路径（可含 `/{date}/` 前缀） | 参数 | 响应 |
|------|------|------|
| `""`、`/` | — | 时间序列：`{code:"200",msg:"success",data:{name,title,series:["yyyy-MM-dd",...]}}` |
| `/3dtiles/...` | 可选查询 | 3D Tiles：`""`/`/` → tileset JSON；其余 → 二进制瓦片 |
| `/dem/elevate` | `points` = `[[lon,lat,alt],...]`（WGS84，URL 编码的 JSON） | `{code,msg,data:{points:[...]}}`（在输入点末尾**追加**高程：3 元素 `[lon,lat,alt]` → `[lon,lat,alt,height]`；2 元素 → `[lon,lat,height]`） |
| `/analysis/sightline` | `source`=`lon,lat,alt`、`target`=`lon,lat,alt` | `{code,msg,data:{isVisable:bool, obstacle?:{point:[x,y,z]}}}` |
| `/compute/different`（无日期） | `date1`、`date2`（`yyyy-MM-dd`）、`polygon`=JSON（可选）、`size`（≤2048，默认 1024） | `{code,msg,data:{result:{cut,fill}, image:{url:"/gisserver/temp/<uuid>.png", widht, height, bbox:[[minx,miny],[maxx,maxy]]}}}`（注意宽字段名实际为 `widht`） |

> `/compute/different` 会在 `/temp/` 下生成一张中间 PNG（`image.url`），可直接用作 `<img src>`。
