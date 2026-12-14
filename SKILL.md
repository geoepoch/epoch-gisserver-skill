---
name: epoch-gisserver-api
description: Use when helping developers call, integrate, or debug the Epoch GisServer HTTP API — OGC services (WMS/WCS/WFS/WNS), tiles (TMS/WMTS), 3D (C3D/CTS/S4D), OpenDRIVE roads (ODS), ArcGIS-compatible REST (/rest), the /console management API, or tool endpoints (dataserver import, mpsserver print, markserver, symbol/style, public scene). Provides the URL model, required params, response envelopes, and verified client-side gotchas.
---

# Epoch GisServer 客户端 API

面向**客户端开发**：调哪个 URL、传什么参数、拿到什么响应。本技能是速查 + 易错点；完整细节见本技能自带的 `references/*.md`，官方索引见 `https://docs.geoepoch.com/llms.txt`。

## 心智模型：两个世界

```
http://<host>:<port>/gisserver
├── 管理台（登录，/console/*）    生产服务：创建/编辑/启停/删、场景、地址库
└── 服务消费（公开，无需鉴权）    客户端真正对接的东西
      ├── /<type>server/{name}    OGC / 瓦片 / 3D
      ├── /rest/...               ArcGIS 兼容
      └── /dataserver|mpsserver|markserver|symbol|style|public/scene|temp  工具类
```

管理台里 `create` 出一个 `name`；`start` 后任何客户端用 `/{type}server/{name}` 消费。**context path 默认 `/gisserver`**。

## 服务类型 → URL 前缀

| 类型 | 创建 `type` | 消费前缀 | 编辑 `type` | 领域文档 |
|------|------|----------|------|------|
| WMS | `WMS` | `/wmsserver/{name}` | `wms` | services.md |
| WCS | `WCS` | `/wcsserver/{name}` | `wcs` | services.md |
| WFS | `WFS` | `/wfsserver/{name}` | `wfs` | services.md |
| WNS（网络分析，非标准） | `WNS` | `/wnsserver/{name}` | `wns` | services.md |
| ODS（OpenDRIVE 道路） | `ODS` | `/odsserver/{name}` | `ods` | services.md |
| TMS（瓦片+WMTS+TileJSON） | `TMS` | `/tmsserver/{name}` | `tms` | tiles-3d.md |
| C3D（3D Tiles） | `C3D` | `/c3dserver/{name}` | `c3d` | tiles-3d.md |
| CTS（地形/高程） | `CTS` | `/ctsserver/{name}` | `cts` | tiles-3d.md |
| S4D（时序 3D/地形分析） | `S4D` | `/s4dserver/{name}` | `s4d` | tiles-3d.md |

未部署服务 → `ServiceExceptionReport`（`Service:{name} is not found`；已停 → `is not running`）。

## 通用约定

- **参数大小写**：动态服务 `/<type>server/*` 参数名大小写不敏感（内部转大写）。但 `REQUEST` 操作名灵敏度因类型而异：**WMS 不敏感；WFS / WNS 大小写敏感**（`GetFeature`）。ArcGIS REST：查询串参数不敏感，**POST 表单字段名敏感**。
- **GET/POST**：多数接口 GET+POST 均可；OGC 以 GET KVP 为主。`f` 必须是 `json`（或 `image` 等规定值）才取对应格式。
- **编码**：文本接口按 UTF-8；个别工具接口以响应声明的 charset 为准。
- **CORS**：服务分发、`/rest`、`/mpsserver`、`/markserver`、`/temp/*` 自动附带；`/dataserver`、`/symbol`、`/style` **不附**。`/rest` 固定 `Access-Control-Allow-Origin: *`；`/console` 的 CORS 只在 JSON(`f=json`) 与 `OPTIONS` 上。
- **JSONP**：仅 `/rest/*`，`?callback=fn`，且只包裹 Content-Type 恰为 `application/json` 的响应（带 charset 的不包裹）。

## 登录 / 鉴权

```text
GET  /login                     → { "key": "<SM2 公钥>" }   (?plain=true = 直接明文登录)
POST /login  username,password,plain?,f=json
                                → { "sessionid": "<JSESSIONID>" }       成功
                                → { "error": 90000, "message": "auth fail" }  失败
```

- 加密登录：`password = sm2.doEncrypt(pwd, key, 1)`（C1C3C2）。明文登录：`plain=true` + 明文密码。
- 默认管理员 **`admin` / `admin`**；会话 Cookie 名 `JSESSIONID`；`username` 必填。
- **登录校验只绑定 `/console/*` 子路径**（且要 `admin` 角色）；**精确路径 `/console` 的 `method=` 管理操作不校验登录态**。`logout=1` → 401。
- 客户端不要描述服务端哈希/解密细节，只按上面调用即可。

## 响应包装（按入口分别解析）

| 入口 | 成功 | 失败 |
|------|------|------|
| 管理台 `/console` | `{ "error":0, ... }` | `{ "error":10000, "message":"..." }` |
| S4D 分析等 JSON 接口 | `{ "code":"200","msg":"success","data":{...} }` | `{ "code":"500","msg":"..." }` |
| 标准 OGC / 瓦片 | 直接 XML / 图片 / 二进制（不套包装） | `ServiceExceptionReport` XML |
| ArcGIS `/rest` | ArcGIS JSON（多数含 `currentVersion:"10.01"`） | `{ "error":{ "code","message" } }` |

> `currentVersion` 不含于 `export`/`query` 结果、ImageServer 信息、Geocode/Geometry 根。

## 管理台 `/console` 速查

公共参数：`method`（默认 `list`）、`f=json`、`name`、`group`、`type`。

- `list`：`servers[]`，`status` 为 `"running"`/`"stoped"`（原文），`created` 为 epoch 毫秒。`extent` 仅在 `e=t` 时返回。`<type>=WMS`（忽略大小写）与 `group` 可过滤。
- `props`：`/console?method=props&type=wms&name=&f=json` → `{error,group,props:{Title,MaxWidth,...},tmsSrvs?}`（`tmsSrvs` 仅 tms）。`view` 是 HTML 渲染，取单服务属性用 `props`。
- `create`：`multipart/form-data`，`type` **大写**、`name`、`title`、`group`、数据字段 `path`（WMS/WFS/WNS）或 `file`（TMS/CTS/C3D/WCS/S4D）；可 `method=create,start`。
- `edit`：`type` **小写**。**WMS 切片路径独立提交**：带 `tilePath` 时其它字段本次不更新 → 「编辑信息」与「编辑 tilePath」分两次提交。
- `modify` 的 `action`：`addLayer`（返回样式页 HTML，非 JSON）｜`setStyle`（`{error:0}`；`save` 参数区分预览/保存）｜`updateModels`（c3d，`{result}`）｜`importData`/`deleteData`（s4d，`{result}`）。
- `start`/`stop`/`remove`：`GET /console?method=start&name=&group=&f=json` → `{error:0}`。
- `reg`：返回**纯文本**（无显式 Content-Type），部分分支拼写为 **`ture`**。
- **C3D 创建 `datatype` 不含 `DAE`**（DAE 仅追加/更新可用）；字段拼写 **`primtiveMerge`**（原文）。
- 场景：`scenelist`→`{error:0,scenes:[{id,name,description,thumbnail,updatedAt}]}`（按文件 mtime 倒序，`updatedAt` 为 epoch 毫秒数字）；`sceneget`；`scenesave`（POST，`scene` 为 **JSON 字符串**，`name` 必填，新建留空 `id`）；`sceneremove`（`id` 空 → `{error:1,message}`，**无 `deleted`**）。
- 地址库 `/console/geocoding/*`（需 admin）：`list`→`{libraries:[{name,categories}]}`；`import`（multipart，**同步**返回 ImportResponse，无进度轮询；`action`=`create`/`update`/`append`，**无 `recreate`**，否则 `action is invalid`）；`delete`（`category` 空删整库）；`status` 保留无内容。

## 消费服务速查（含易错点）

### WMS `/wmsserver/{name}`
- `GetCapabilities`：**`SERVICE` 必须精确为 `WMS`（大小写敏感）**；传 `UPDATESEQUENCE` 会报错；`PROJECT` 无效果。
- `GetMap`：`LAYERS` 缺失报 `LAYERS is NULL!`，层不存在报 `LayerNotDefined`；`CRS` 或 `SRS` 至少一个；**`CRS=EPSG:4326` 且 `VERSION=1.3.0` 时 BBOX 轴序为 `miny,minx,maxy,maxx`**；非 `image/png` 格式实际按 JPEG 渲染；宽度/高度受服务 `MaxWidth/MaxHeight`（默认 2048）与 `LayerLimit`（64）限制。
- `GetFeatureInfo`：`QUERY_LAYERS`、`I/J`（缺省回退 `X/Y`）；`INFO_FORMAT` 含 `JSON` → GeoJSON。
- `GetLegendGraphic`：**返回空**，图例请用 `/symbol/icon`。

### WCS `/wcsserver/{name}`
- **仅 `GetCapabilities` 需 `SERVICE=WMS`（大写）**；`GetMap` 不校验 `SERVICE`。
- `TRANSPARENT`/`BGCOLOR` 对 WCS 无效；缺 `LAYERS` 取按名排序的第一个覆盖（多覆盖请显式指定）。
- 单覆盖 WMTS 子服务：`/wcsserver/{name}/{coverageName}/...`。

### WFS `/wfsserver/{name}`
- GET KVP 操作名**大小写敏感**；POST 请求体 XML，根元素 `service="WFS" version="1.1.0"`。
- `GetFeature`：`TYPENAME` 必填；**GET 分页用 `MAXFEATURES`**（`startindex`/`count` 在 GET 不生效）；`FORMAT=JSON` → GeoJSON。
- `Transaction`（Insert/Update/Delete）**仅 POST**。
- `/wfsserver/{name}/attachments/...` 直接下载附件（Content-Type 按扩展名，回退 octet-stream）。

### WNS `/wnsserver/{name}`（WFS 家族）
- 仅 KVP（GET/表单 POST），操作名大小写敏感；未识别 `REQUEST` 回退 WFS 解析器。
- 操作：`FindConnected`/`FindDisconnected`(`FLAG`)、`FindPath`/`FindRoute`(`START`,`END`)、`FindServiceArea`(`FLAG`,`BREAKS`)、`FindEdge`(`FLAG`)；公共 `TOLERANCE`/`BARRIERS`/`PROPERTYNAME`/`FORMAT=JSON`。

### ODS `/odsserver/{name}`（路径式子接口，非 KVP）
- `GET /getFeature?types=&box=xmin,ymin,xmax,ymax`
- `GET /findRoute?start=x,y&end=x,y&tolerance=10`：`start`/`end` 必填；非 2 元素按 `0,0`；`tolerance` 为 double（默认 10）。

### TMS `/tmsserver/{name}`
- 子路径：`""`/`/tile.xml`/`/tilemapresource.xml` → TileMap XML；`/tilejson.json`；`/layers`/`/styles`（无元数据时 404）；其余按模板取瓦片 `/tmsserver/{name}/{LEVEL}/{X}/{Y}.{ext}`。
- **Y 轴约定**：默认 TMS（0=最南）；`?scheme=xyz` 翻转 `y'=2^level-1-y`（左上）。用 `{z}/{x}/{y}` 模板的客户端（Leaflet/OL/Mapbox）**必须带 `?scheme=xyz`**。
- `Content-Encoding: gzip` 仅当 mime **以 `mvt` 结尾**（如 `application/mvt`），`application/vnd.mapbox-vector-tile` 不带。
- `ETag` + `If-None-Match` → 304（IMS 只在加速/ArcGIS 路径生效）；缺瓦片 404。
- `/tilejson.json`：`tilejson:"2.1.0"`、`scheme:"xyz"`、`tiles` 模板自带 `?scheme=xyz`、`available` 行号已翻转为 XYZ —— 可整体喂给地图库。
- **TileJSON 不是独立服务**，是 TMS 的元数据文档。

### WMTS（复用 TMS 入口）
- `SERVICE=WMTS` 且带 `REQUEST` 时按 WMTS，否则回退 TMS。
- 能力：`?SERVICE=WMTS&REQUEST=GetCapabilities` 或 `/1.0.0/WMTSCapabilities.xml`；`Cache-Control: max-age=600`（配置了 Cascade 时不设）。
- 取瓦片：`REQUEST=GetTile&TILEMATRIX=&TILEROW=&TILECOL=`；**`TILEROW` 仅在服务 `inverse`（`direction≠false`）时翻转，与 TMS 的 `scheme` 无关，WMTS 不接受 `scheme`**。不支持 `GetFeatureInfo`。

### C3D `/c3dserver/{name}`
- 前缀修饰：`/roi/{x1,y1,...}/...`、`/id/{id1,id2,...}/...`。
- 根（`""`/`/tileset.json`/`/tiles.json`）→ 根 tileset JSON（**唯一 `application/json`**）；`?factor` 缩放所有 `geometricError`。查询串透传到子内容 **仅限 linked 资源**（`.c3d/.c3d2/.pkg` + BatchTable Link），目录/zip/VFS/MongoDB 不转发。
- 内容类型随源：`.pkg`→octet-stream；`.c3d/.c3d2` 瓦片→`application/cmpt-octet-stream`。

### CTS `/ctsserver/{name}`
- 复用 TMS：继承 `/tile.xml`、`/tilejson.json`、路径模板瓦片；**`/layers`/`/styles` 恒 404**，**无 WMTS**。
- `/layer.json` → Cesium 地形 `layer.json`，`format:"quantized-mesh-1.0"`；直接 heightmap 时 `scheme:"tms"`、`tiles:{z}/{x}/{y}.terrain`（不含 `?scheme=xyz`）。
- 地形瓦片 `application/octet-stream`（直接 heightmap 时不设 Content-Type）；缺块返回空白高程块（非 404）。

### S4D `/s4dserver/{name}`（`{code,msg,data}` 信封）
- 可选 `/{yyyy-MM-dd}/` 选时间切片；缺省 `/3dtiles` 用**最新**、`/dem` 与 `/analysis` 用**最早**。
- `/dem/elevate?points=[[lon,lat,alt],...]`（URL 编码 JSON）：在点末尾**追加**高程（3 元素→4 元素，2 元素→3）。
- `/analysis/sightline?source=lon,lat,alt&target=lon,lat,alt` → `{isVisable:bool, obstacle?}`（**拼写 `isVisable`**）。
- `/compute/different?date1=&date2=&polygon=&size=`（≤2048，默认 1024）→ `data.result{cut,fill}`、`data.image{url:"/gisserver/temp/<uuid>.png", widht(拼写), height, bbox}`。

## ArcGIS 兼容 REST `/rest/*`

路由：WMS→`/rest/services/{name}/MapServer`；WFS→`.../FeatureServer`；**TMS 在目录里也标 `MapServer`**（取瓦片走 `/MapServer/tile/{level}/{row}/{column}`，`row`=TMS 行号 0=最南，无 `scheme`）；WCS 覆盖→`.../{coverageName}/ImageServer`；内置 `/rest/services/Geometry/GeometryServer`；地址库 `/rest/services/Locators/{name}/GeocodeServer`。

- 目录 `GET /rest/services` 含 `Geometry` 项 + WCS 文件夹。**未知服务名 → HTTP 400 + 纯文本**（非 `{error:{}}`）；**未知文件夹 → 200 空目录**。
- `MapServer/export`：`f=image` 返回二进制；否则 JSON（`href` 指向 `/wmsserver/{name}` GetMap）。`dpi` **仅支持 96**。
- `MapServer/tile/{level}/{row}/{column}`：需启切片缓存，否则 404；`row` 为 TMS 行号。
- `FeatureServer/query`（多图层）：`layerDefs` 三种写法（JSON 数组 / JSON 对象 / `"0:where;1:where"`）；**多图层的 `where`/`outFields` 必须写进 `layerDefs`，顶层 `where` 不生效**；用 POST 提交。
- FeatureLayer 编辑：`addFeatures`/`updateFeatures`/`deleteFeatures`/`applyEdits` 写入数据源；**仅 JMS 集群广播刷新到其他节点，执行节点跳过自身消息，单机无本地缓存刷新**。
- ImageServer `/tile` 固定 256×256（`size/imageSR/time` 无效）；`/histograms` 返回空；`exportImage` `f=json`→`href` 指 `/temp/...`。
- `ComputeServer` 根路径读 `f`，`expr`+`args` 做栅格代数。
- 通用 query 参数 `time`/`relationParam`/`outSR`/`orderByFields` **接收但不生效**；`startIndex`/`count` 分页扩展可用。

## 工具类接口

- **`/dataserver/import`**（multipart，字段 `shapefile`/`dbasefile`/`excelfile`、`url`=JDBC…）：`action`=`create`(默认)/`recreate`/`append`（**无 `update`**）。错误 `code`：请求/IO=`"1"`，否则 101/102/201/202/203/204/205/206/207。**远程 URL 导入不可用**（会返回 `"IO error shapefile is empty"`），只能 multipart 上传。
- **`/dataserver/status`**（轮询，会话绑定）：`{action:transfer|import, status:started|processing|finished|success|error, progress:"45%", total, successed, message}`；**终态以 `success` 为准**（`finished` 仅表示阶段结束）；无进度返回 `{}`。
- **`/mpsserver`**：POST JSON 作业（`{width,height,format,map:{minx,miny,maxx,maxy,srs,layers}}`）→ 纯文本作业 URL；`GET /mpsserver/{id}` 渲染图片；单线程队列、单作业约 60s 超时；404=不存在。
- **`/markserver`**：POST JSON（`text,icon,iconSize,iconOffset,title,desc,crs`）→ 纯文本 URL；`GET /markserver/{md5}` 返回 TSV，**`point` 列是 `纬度,经度`（y,x）**；结果取会话，`md5` 仅为外观。
- **`/symbol/icon?s=&t=`** → 32×32 PNG 图例（max-age 600）。
- **`/symbol/graphic`**：`GET ?n={service}&f={file}` 的 `f` 必须是 **POST 上传后回显的值**（传裸文件名找不到）；POST 上传回显 `filename.<毫秒>`。
- **`/style/preview`**：生成样式/注记预览 PNG，参数同 `setStyle`。
- **`/public/scene?id={32位hex}`** → `{error:0,id,name,description,scene,updatedAt}`；`id` 非 32 位 hex → 404；`updatedAt` 为 **epoch 毫秒数字**；`Cache-Control: max-age=60`。

## 完整文档索引（本技能自带，见 `references/`）

| 文件 | 内容 |
|------|------|
| `references/README.md` | 快速开始、登录、约定、类型→URL 总表、响应/缓存 |
| `references/console.md` | `/console` 管理台（增删改查、启停、场景、地址库） |
| `references/services.md` | WMS / WCS / WFS / WNS / ODS 消费 |
| `references/tiles-3d.md` | TMS / WMTS / C3D / CTS / S4D 消费 |
| `references/rest-arcgis.md` | ArcGIS 兼容 `/rest/*` |
| `references/tools.md` | dataserver / mpsserver / markserver / symbol / style / public scene |

> 这些副本与仓库 `docs/api/*.md` 内容一致，随技能一起分发，脱离本仓库亦可独立使用。

官方文档索引：`https://docs.geoepoch.com/llms.txt`（产品概述、部署、地图设计、服务管理、各服务类型、场景管理、TileBuilder、MCP 服务）。

> 本文档只描述客户端契约；不要引入服务端实现细节（类名、加密/哈希、文件路径等）。
