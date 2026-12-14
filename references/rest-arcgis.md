# ArcGIS 兼容 REST API（`/rest/*`）

提供与 ArcGIS GeoServices 风格一致的服务：目录、地图导出、要素查询/编辑、瓦片、影像、几何运算、地址匹配等。适合用 ArcGIS JS API / Esri Leaflet 等现成 ArcGIS 客户端直接接入。

- **Base URL**：`http://<host>:<port>/gisserver/rest`
- **默认响应**：JSON（`application/json`）。多数信息 / 目录类响应含 `currentVersion: "10.01"`（但 `export`/`query` 结果、ImageServer 信息、Geocode/Geometry 根等不含）。
- **参数大小写**：查询串参数不敏感；POST 表单字段名大小写敏感。
- **JSONP**：GET 加 `callback=fn` 生效（仅对 Content-Type 恰为 `application/json` 的响应；部分带 `charset` 的 JSON 端点不会被包裹）。见 [README](./README.md#2-登录管理台) 的 JSONP 说明。
- **鉴权**：**不鉴权**，可直接跨域调用。
- **特性开关**：`export`（MapServer）、`exportImage`（ImageServer）以及 ComputeServer 根路径会读取 `f` 参数（按 `f` 输出 JSON 或二进制）；其余**元数据 / 查询类**端点忽略 `f`，恒返回 JSON（瓦片、二进制资源类端点本就返回图像）。

## 服务路由与类型映射

`/rest/services` 下，管理台里创建的服务会按其类型暴露为对应的 ArcGIS 服务：

| GIS 服务类型 | ArcGIS 服务 / URL |
|------|------|
| `WMS` | `/rest/services/{name}/MapServer`（地图 + 图层查询） |
| `WFS` | `/rest/services/{name}/FeatureServer` |
| `TMS` | 在目录中与 WMS 一样标为 `MapServer`（无法仅凭类型区分），服务挂在 `/rest/services/{name}/MapServer` 下 |
| WCS 覆盖 | `/rest/services/{name}/{coverageName}/ImageServer` |
| 几何运算（内置） | `/rest/services/Geometry/GeometryServer` |
| 地址匹配库 | `/rest/services/Locators/{name}/GeocodeServer` |

---

## 目录与信息

### `GET|POST /rest/services`

服务目录。

```json
{
  "currentVersion": "10.01",
  "folders": ["Locators"],
  "services": [
    { "name": "china", "type": "MapServer" },
    { "name": "china_wfs", "type": "FeatureServer" }
  ]
}
```

> 实际目录还会包含一个 `Geometry`（几何服务）项，`folders` 中也可能列出各 WCS 服务文件夹；上面仅为示例。

### `GET|POST /rest/services/{folderName}`

文件夹目录（如 `Locators` 返回各地址匹配库；WCS 文件夹返回各覆盖的 `ImageServer`）。

### `GET|POST /rest/info`

`{ "soapUrl", "secureSoapUrl", "authInfo", "currentVersion" }`

---

## MapServer（WMS）

Base：`/rest/services/{serverName}/MapServer`（当对应服务为 WMS）

### `GET|POST /MapServer`

地图服务信息（`layers`、`tileInfo`、`supportedImageFormatTypes:"png,jpeg,gif"`、`capabilities:"Map"` 或 `"Map,Query"`）。

### `GET|POST /MapServer/export`

导出地图图片。

| 参数 | 说明 |
|------|------|
| `bbox` | `minx,miny,maxx,maxy` |
| `size` | `width,height` |
| `bboxSR` / `imageSR` | 包围盒 / 输出坐标系 |
| `format` | 如 `png`、`jpeg` |
| `dpi` | 分辨率（仅支持 `96`，其它值报错） |
| `layerDefs` / `layers` | 图层过滤 / 显示图层 |
| `transparent` | 是否透明 |
| `f` | **`f=image` → 直接返回二进制图片**；否则返回 JSON 元数据（含指向 `/wmsserver/{name}` GetMap 的 `href`） |

JSON 响应示例：
```json
{ "href": "http://host/gisserver/wmsserver/china?...",
  "width": 800, "height": 600, "extent": {...}, "scale": 12345.6 }
```

### `GET|POST /MapServer/identify`

参数：`geometry`, `geometryType`, `sr`, `layerDefs`, `layers`, `tolerance`, `mapExtent`, `imageDisplay`, `returnGeometry`, `maxAllowableOffset`。

### `GET|POST /MapServer/find`

参数：`searchText`, `contains`, `searchFields`, `sr`, `layerDefs`, `layers`, `returnGeometry`, `maxAllowableOffset`。

### `GET /MapServer/tile/{level}/{row}/{column}`

二进制瓦片。Content-Type 由瓦片格式决定（png/jpeg/gif）。携带 `Last-Modified`、`Cache-Control: max-age=60`，支持 `If-Modified-Since` → 304。无瓦片 → 404（该服务须启用切片缓存，否则一律 404）。路径 `row` 为 **TMS 行号**（0 为最南一行），不翻转为 XYZ 约定。

---

## MapLayer（MapServer 图层）

Base：`/rest/services/{serverName}/MapServer/{layerName}`（要素查询委托给关联的 WFS 服务）

### `GET|POST /MapServer/{layerName}`

图层信息（`id` = 图层索引、`name`、`capabilities:"Query"`、字段定义等）。

### `GET|POST /MapServer/{layerName}/query`

单图层要素查询，参数见[通用 query 参数](#通用-query-参数)。

---

## FeatureServer（WFS）

Base：`/rest/services/{serverName}/FeatureServer`

### `GET|POST /FeatureServer`

`{ serviceDescription, layers:[{id,name}], currentVersion }`

### `GET|POST /FeatureServer/query`

**多图层**查询，返回 `{ layers:[ QueryResponse, ... ] }`。

`layerDefs` 支持三种写法（按顺序识别）：
1. JSON 数组：`[{"layerId":0,"where":"...","outFields":"..."}]`
2. JSON 对象：`{"0":"where 子句"}`
3. 字符串：`"0:where;1:where"`

其余参数同[通用 query 参数](#通用-query-参数)（不含 `objectIds`）。注意：多图层查询的 `where` / `outFields` 需写在各层 `layerDefs` 里，顶层 `where` 不生效；`layerDefs` 请用表单（POST）提交。

### `GET|POST /FeatureServer/{layerName}` → FeatureLayer

### FeatureLayer 子资源（`/rest/services/{name}/FeatureServer/{layerName}/...`）

| 方法 & 路径 | 说明 | 关键参数 |
|------|------|----------|
| `GET\|POST /` | 图层信息 | — |
| `GET\|POST /query` | 单图层要素查询 | 见[通用 query 参数](#通用-query-参数) |
| `GET\|POST /queryRelatedRecords` | 关联记录 | `objectIds, relationshipId, outFields, definitionExpression, returnGeometry, outSR` |
| `POST /addFeatures` | 新增要素 | `features`（JSON） |
| `POST /updateFeatures` | 更新要素 | `features`（JSON） |
| `POST /deleteFeatures` | 删除要素 | `objectIds, where, geometryType, geometry, inSR, spatialRel` |
| `POST /applyEdits` | 批量编辑 | `adds, updates, deletes` |
| `GET\|POST /{featureId}` | 单要素 | 路径参数 `featureId`，返回 `{ "feature": {...} }` |

> 编辑类操作将数据写入数据源。若配置了 JMS 集群，会向**其他节点**广播刷新消息（执行编辑的节点**不处理自身消息**，也无显式本地缓存刷新）；其他节点刷新后才可读到新数据。单机无集群时不会自动刷新缓存。

---

## TileServer（TMS，挂在 MapServer 路径）

Base：`/rest/services/{serverName}/MapServer`（当对应服务为 TMS）

| 方法 & 路径 | 说明 |
|------|------|
| `GET /MapServer` | 瓦片服务信息 |
| `GET /MapServer/tile/{level}/{row}/{column}` | 二进制瓦片，MIME 取自瓦片集；支持 304 |

> URL 段顺序为 `{level}/{row}/{column}`，其中 `row` 直接对应 TMS 行号（0 为最南一行），与 ArcGIS 常规“行 0 在最北”的约定相反；该路径不支持 `?scheme=xyz`，客户端需按 TMS 行号发起请求。

---

## ImageServer（WCS 覆盖）

Base：`/rest/services/{serverName}/{coverageName}/ImageServer`

| 方法 & 路径 | 说明 | 关键参数 |
|------|------|----------|
| `GET\|POST /` | 影像服务信息 | — |
| `GET /keyProperties` | 关键属性 | — |
| `GET\|POST /tile/{level}/{row}/{column}` | 瓦片（固定 256×256；`size`/`imageSR`/`time` 接收但不生效） | `format` |
| `GET\|POST /histograms` | 直方图（当前返回空） | — |
| `GET\|POST /exportImage` | 导出影像 | `bbox, size, imageSR, bboxSR, time, format, pixelType, noData, bandIds, renderingRule, interpolation, f`（`f=json` → JSON，`href` 指向 `/temp/{uuid}.{ext}`；否则二进制） |
| `GET\|POST /identify` | 影像拾取 | `geometry, geometryType, renderingRule, pixelSize, time, returnGeometry` |

## ComputeServer（栅格计算）

Base：`/rest/services/{serverName}/ComputeServer`

| 方法 & 路径 | 说明 | 关键参数 |
|------|------|----------|
| `GET\|POST /` | 影像代数导出 | `bbox, size, imageSR, bboxSR, time, format, pixelType, noData, bandIds, expr, args, interpolation, f` |

`f=json`（或未产出图像且 `f` 为空）→ JSON `ExportResponse`（`href` 指向 `/temp/...`）；否则二进制图片。`expr`+`args` 用于地图代数表达式。

---

## GeocodeServer（地址匹配）

Base：`/rest/services/Locators/{serverName}/GeocodeServer`

| 方法 & 路径 | 说明 | 关键参数 |
|------|------|----------|
| `GET\|POST /` | 服务信息 | — |
| `GET\|POST /findAddressCandidates` | 正向匹配候选 | `singleLine, maxLocations, outFields, outSR, searchExtent, location, distance, category`（`singleLine` 为空时，其余查询参数会被收集为结构化地址字段） |
| `GET\|POST /geocodeAddresses` | 批量匹配 | `addresses, outSR, category` |
| `GET\|POST /reverseGeocode` | 逆地理编码 | `location, distance, outSR` |

> `outSR`、`searchExtent` 被接收但不参与底层匹配计算。

---

## GeometryServer（几何运算）

Base：`/rest/services/Geometry/GeometryServer`

每个操作均提供 **GET（QueryParam）与 POST（FormParam）** 两种形式，参数名一致，返回 JSON。

| 路径 | 参数 |
|------|------|
| `GET\|POST /` | 服务信息 |
| `/project` | `geometries, inSR, outSR` |
| `/buffer` | `geometries, inSR, outSR, bufferSR, distances, unit, unionResults` |
| `/areasAndLengths` | `polygons, sr, lengthUnit, areaUnit, calculationType` |
| `/lengths` | `polylines, sr, lengthUnit, geodesic, calculationType` |
| `/labelPoints` | `polygons, sr` |
| `/simplify` | `geometries, sr` |
| `/union` | `geometries, sr` |
| `/convexHull` | `geometries, sr` |
| `/cut` | `cutter, target, sr` |
| `/difference` | `geometries, geometry, sr` |
| `/distance` | `geometry1, geometry2, sr, distanceUnit, geodesic` |
| `/intersect` | `geometries, geometry, sr` |
| `/relation` | `geometries1, geometries2, sr, relation, relationParam` |

几何对象采用 ArcGIS JSON 几何表示，通常形如：
```json
{ "geometryType": "esriGeometryPoint", "geometry": { "x": 108.9, "y": 34.2 } }
```

---

<a id="通用-query-参数"></a>
## 通用 query 参数

`MapServer/{layer}/query`、`FeatureServer/query`、`FeatureServer/{layer}/query` 共用（`FeatureServer/query` 不含 `objectIds`）：

| 参数 | 说明 |
|------|------|
| `objectIds` | ID 列表（逗号分隔） |
| `where` | 属性过滤 SQL 片段 |
| `geometry`, `geometryType`, `inSR`, `spatialRel`, `relationParam` | 空间过滤（`relationParam` 接收但不生效） |
| `time` | 时间范围（接收但不生效） |
| `outFields` | 返回字段（`*` 或逗号列表） |
| `returnGeometry` | 是否返回几何 |
| `outSR` | 输出坐标系（接收但不生效，结果不重投影） |
| `returnIdsOnly` | 仅返回 ID |
| `returnCountOnly` | 仅返回计数 |
| `orderByFields` | 排序字段（接收但不生效） |
| `outStatistics`, `groupByFieldsForStatistics` | 统计 / 分组 |
| `startIndex`, `count` | 分页（扩展参数） |

`QueryResponse` 主要字段：`id`（图层序号，用于多图层 `layers[]` 对齐）、`objectIdFieldName`、`globalIdFieldName`、`geometryType`、`spatialReference`、`fields`、`fieldAliases`、`features[]`（以及 `objectIds` / `count`，视 `returnIdsOnly` / `returnCountOnly` 而定）。

---

## 注意事项

- TMS 服务在目录里与 WMS 一样标为 `MapServer`，URL 同样是 `/…/MapServer`（取瓦片用 `/MapServer/tile/{level}/{row}/{column}`，`row` 为 TMS 行号，0 为最南一行）。
- 访问不存在的 **服务名** → 返回 **HTTP 400**，响应体为**纯文本错误消息**（并非 `{error:{...}}` 结构）；不存在的 **文件夹** → 返回 200 的空目录（而非报错）。
- 地图打印（Print）不在 `/rest` 下提供，请用 `/mpsserver/*`（见 [tools.md](./tools.md#mpserver)）。
