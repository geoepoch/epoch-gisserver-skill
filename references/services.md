# 消费地图 / 要素 / 分析服务（WMS / WCS / WFS / WNS / ODS）

这些服务由管理台中创建的对应类型服务发布而来。所有请求走统一入口：

```
GET|POST  /gisserver/<type>server/{serviceName}?<KVP 参数>
```

- `<type>server`：按类型固定的前缀（见下）。
- `{serviceName}`：管理台里创建服务时填写的 `name`。
- **参数名大小写不敏感**（内部统一大写）。
- 但 `REQUEST` 的**操作名**大小写敏感度因类型而异：WMS 用忽略大小写；WFS / WNS 需写标准写法（`GetMap`、`GetFeature` 等）。

---

## WMS

前缀：`/gisserver/wmsserver/{serviceName}`　响应：XML / 图片

支持操作（`REQUEST`，不区分大小写）：`GetCapabilities`、`GetMap`、`GetFeatureInfo`、`GetLegendGraphic`。仅 KVP（GET 查询串）。

### GetCapabilities

`GET /wmsserver/{name}?SERVICE=WMS&REQUEST=GetCapabilities`

| 参数 | 必填 | 说明 |
|------|------|------|
| `SERVICE` | 是 | 必须精确为 `WMS`（大小写敏感） |
| `REQUEST` | 是 | `GetCapabilities` |
| `UPDATESEQUENCE` | 否 | 标准参数；当前版本传入会触发异常，请勿使用 |

响应 `text/xml`，WMS **1.3.0** 能力文档。`<Request>` 中声明 `GetCapabilities` 与 `GetMap`（其余操作虽可用，但不在此广告）。

### GetMap

`GET /wmsserver/{name}?SERVICE=WMS&REQUEST=GetMap&LAYERS=...&BBOX=...&WIDTH=...&HEIGHT=...&CRS=...&FORMAT=image/png`

| 参数 | 必填 | 说明 |
|------|------|------|
| `REQUEST` | 是 | `GetMap` |
| `LAYERS` | 是 | 逗号分隔图层名；缺失报错 `LAYERS is NULL!`，层名不存在报 `LayerNotDefined` |
| `STYLES` | 否 | 逗号分隔样式，与 `LAYERS` 对齐；缺省空 |
| `CRS` | 是* | 坐标系，如 `EPSG:4326`、`EPSG:3857` |
| `SRS` | 是* | `CRS` 的兼容别名（`CRS` 缺省时读取） |
| `BBOX` | 是 | `minx,miny,maxx,maxy`。当 `CRS=EPSG:4326` 且 `VERSION=1.3.0` 时按 `miny,minx,maxy,maxx` 轴序解析 |
| `WIDTH` / `HEIGHT` | 是 | 像素，正整数，且不超过服务的 `MaxWidth`/`MaxHeight` |
| `FORMAT` | 是 | `image/png`、`image/jpeg`、`image/gif`（须与能力文档一致） |
| `BGCOLOR` | 否 | 背景色，如 `0xFFFFFF` |
| `TRANSPARENT` | 否 | `true` 时透明背景 |
| `PROJECT` | 否 | 保留参数，当前无额外效果 |
| `VERSION` | 否 | 仅影响 EPSG:4326 轴序判定（`1.3.0`） |

\* `CRS` 与 `SRS` 至少提供一个。

响应 `Content-Type` 为请求的 `FORMAT`。注意：`image/png` 走 PNG 渲染，其余格式（含 `image/gif`）实际按 JPEG 渲染。

示例：
```
/wmsserver/china?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap
  &LAYERS=bou1_4l&STYLES=&CRS=EPSG:4326
  &BBOX=73,18,135,54&WIDTH=800&HEIGHT=600&FORMAT=image/png
```

### GetFeatureInfo

`GET /wmsserver/{name}?REQUEST=GetFeatureInfo&QUERY_LAYERS=...&BBOX=...&WIDTH=..&HEIGHT=..&I=..&J=..`

| 参数 | 必填 | 说明 |
|------|------|------|
| `REQUEST` | 是 | `GetFeatureInfo` |
| `QUERY_LAYERS` | 是 | 逗号分隔待查询图层 |
| `CRS` / `SRS` | 是* | 同 GetMap |
| `BBOX` | 是 | 同 GetMap（含 1.3.0+4326 轴序） |
| `WIDTH` / `HEIGHT` | 是 | 像素 |
| `I` / `J` | 是 | 像素坐标（左上为原点）；都缺省时回退读取 `X` / `Y` |
| `FEATURE_COUNT` | 否 | 最大返回要素数，>1 生效 |
| `INFO_FORMAT` | 否 | 含 `JSON` → 返回 GeoJSON；否则 XML |

响应：
- `INFO_FORMAT` 含 `JSON` → `application/json; charset=UTF-8`，GeoJSON FeatureCollection。
- 否则 → `text/xml; charset=UTF-8`，`<FeatureInfoResponse version="1.3.0">`。

### GetLegendGraphic

| 参数 | 必填 | 说明 |
|------|------|------|
| `LAYER` | 是 | 图层名 |
| `FORMAT` | 是 | `image/png` / `image/jpg` / `image/jpeg` |
| `WIDTH` / `HEIGHT` | 否 | 像素尺寸 |

> 该操作当前可用但**不产出图例内容**（返回空）。做图例请用 [tools.md#symbol-icon](./tools.md#symbol-icon) 的符号图标。

---

## WCS

前缀：`/gisserver/wcsserver/{serviceName}`（栅格/覆盖，WMS 风格接口）

### 覆盖列表 / 出图（服务根）

`/wcsserver/{name}?REQUEST=GetCapabilities|GetMap&...`

- `REQUEST=GetCapabilities` → `text/xml`（WMS 风格能力文档）。
- `REQUEST=GetMap` → 按 WMS 参数出图（`LAYERS`、`BBOX`、`WIDTH`、`HEIGHT`、`CRS`/`SRS`、`FORMAT` 等；`TRANSPARENT`/`BGCOLOR` 对 WCS 出图无效）。覆盖源取 `LAYERS` 第一个；未给出时取按名称排序后的第一个覆盖（存在多个覆盖时请显式指定 `LAYERS`）。Content-Type 由覆盖决定。
- 支持的源文件类型：`.tif` `.img` `.raw` `.dat` `.asc` `.grd`。

> WCS 复用 WMS 风格解析：**仅 `GetCapabilities`** 需带 `SERVICE=WMS`（大写），否则报错；`GetMap` 不校验 `SERVICE`。

### 单覆盖 WMTS 子服务

`/wcsserver/{name}/{coverageName}/...` → 转交该覆盖的 WMTS 服务（能力文档与取瓦片，参数见 [tiles-3d.md#wmts](./tiles-3d.md#wmts)）。

---

## WFS

前缀：`/gisserver/wfsserver/{serviceName}`　响应：GML / GeoJSON / XML

- **GET**：KVP 解析；操作名**大小写敏感**。
- **POST**：请求体为 XML（根元素带 `service="WFS"` 属性）。
- 特殊路径 `/{serviceName}/attachments/...`：直接下载附件（Content-Type 按文件扩展名推断，未知类型回退 `application/octet-stream`，带 `Content-Disposition`）。

响应 Content-Type 选择：
- `FORMAT=JSON` → `application/json`（GeoJSON）
- 否则 `VERSION=1.0.0` → `text/xml; subtype="gml/2.1"`；其它 → `text/xml; subtype="gml/3.1.1"`

### GET 操作

**`REQUEST=GetCapabilities`** → WFS **1.0.0** XML 能力文档（广告 `GetCapabilities`/`DescribeFeatureType`/`GetFeature`）。

**`REQUEST=GetFeature`**

| 参数 | 必填 | 说明 |
|------|------|------|
| `TYPENAME` | 是 | 逗号分隔要素类型 |
| `PROPERTYNAME` | 否 | 逗号分隔属性，数量须与 `TYPENAME` 对齐 |
| `FEATUREID` | 否 | 按 ID 取要素；与 `BBOX`/`FILTER` 互斥 |
| `BBOX` | 否 | 空间范围过滤；与 `FEATUREID`/`FILTER` 互斥 |
| `FILTER` | 否 | OGC 过滤表达式 |
| `MAXFEATURES` | 否 | 最大要素数（**推荐用于分页**） |
| `VERSION` | 否 | `1.0.0` 时对 GML2 过滤做转换 |
| `FORMAT` | 否 | `JSON` → 返回 GeoJSON |

> 经 GET 时分页请用 `MAXFEATURES`；`startindex`/`count` 在 GET 路径下不生效。

**`REQUEST=DescribeFeatureType`**：`TYPENAME`（可选，逗号分隔）。响应 `text/xml; subtype=gml/3.1.1`（或 `1.0.0` 时 `gml/2.1`）。

### POST 操作（XML body）

请求体根元素名即操作名，需 `service="WFS"`、`version="1.1.0"`：

| 操作 | 说明 |
|------|------|
| `GetFeature` | 根属性 `maxFeatures` / `startIndex` / `count` / `format`；含一个或多个 `<Query typeName=...>`（`<PropertyName>`、`<Filter>`） |
| `Transaction` | 支持 `<Insert>`、`<Update typeName>`、`<Delete typeName>`。**仅 POST** |
| `DescribeFeatureType` | `<TypeName>` 列表 |
| `GetCapabilities` | — |

事务插入示例：
```xml
<wfs:Transaction service="WFS" version="1.1.0" xmlns:wfs="http://www.opengis.net/wfs">
  <wfs:Insert>
    <feature> ... </feature>
  </wfs:Insert>
</wfs:Transaction>
```

---

## WNS

前缀：`/gisserver/wnsserver/{serviceName}`（网络分析，协议上属于 WFS 家族）

- 仅支持 KVP（GET 或表单 POST），不支持 XML POST；操作名**大小写敏感**。
- 未识别的 `REQUEST` 回退到 WFS 解析器（故 `GetFeature`、`DescribeFeatureType` 亦可用）。

| `REQUEST` | 必填参数 | 说明 |
|-----------|----------|------|
| `FindConnected` | `FLAG`（可重复） | 查找连通要素 |
| `FindDisconnected` | `FLAG`（可重复） | 查找不连通要素 |
| `FindPath` | `START`, `END` | 最短路径 |
| `FindRoute` | `START`, `END`（`TACTIC` 可选） | 最优路径 |
| `FindServiceArea` | `FLAG`, `BREAKS`（`TACTIC`,`RETURNTRACES` 可选） | 服务区分析 |
| `FindEdge` | `FLAG` | 边查询 |
| `GetCapabilities` | — | 能力文档（WFS 1.0.0 + 网络能力） |

**公共参数**（所有 Find*）：

| 参数 | 说明 |
|------|------|
| `TOLERANCE` | 容差（double） |
| `BARRIERS` | 障碍 |
| `PROPERTYNAME` | 返回属性（逗号分隔） |
| `FEATURETYPE` | 结果要素类型过滤（逗号分隔） |
| `RETURNFLAG` | 默认 `true`；`false` 不返回标记要素 |
| `TRACEEND` | `true` 返回追踪终点 |
| `FORMAT` | `JSON` → GeoJSON |

响应复用 WFS 编码器：GML 或 GeoJSON（按 `FORMAT`）。

---

<a id="ods"></a>
## ODS（OpenDRIVE 道路）

前缀：`/gisserver/odsserver/{serviceName}`（路径式子接口，非 KVP `REQUEST`）

数据源为单个 `.xodr` 文件；响应为格式化的 GeoJSON `FeatureCollection`（按需查询道路要素、规划路径）。

| 路径 | 参数 | 说明 |
|------|------|------|
| `GET /odsserver/{name}/getFeature` | `types`（逗号分隔，可选）、`box`=`xmin,ymin,xmax,ymax`（可选） | 按类型/矩形范围返回道路要素 |
| `GET /odsserver/{name}/findRoute` | `start`=`x,y`、`end`=`x,y`、`tolerance`（double，默认 10） | 在道路网络上规划路径 |

`start`/`end` 必填（为空报错），格式为 `"x,y"`；非 2 元素时按 `0,0` 处理，非数字报错。`tolerance` 须为 double。

---

## 服务属性对客户端的影响

创建/编辑服务时可设置以下属性，它们会改变你请求时的上限与行为：

| 属性 | 适用 | 影响 |
|------|------|------|
| `MaxWidth` / `MaxHeight` | WMS | 单次出图最大像素（默认 2048） |
| `LayerLimit` | WMS | 单请求最大图层数（默认 64） |
| `MaxFeature` | WMS / WFS | 单请求最大要素数（默认 2000） |

超出上限的 `WIDTH`/`HEIGHT` 会被拒绝；`LAYERS` 超出 `LayerLimit` 会报错。设置方法见 [console.md#编辑服务methodedit](./console.md#编辑服务methodedit)。
