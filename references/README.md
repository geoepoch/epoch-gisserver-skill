# Epoch GisServer 客户端 HTTP API 文档

Epoch GisServer 是一个 GIS 服务端。它把磁盘上的数据（Shapefile、GeoJSON、影像、瓦片、3D 模型、地址库等）发布为标准的**地图服务、要素服务、瓦片服务、3D 服务、地址匹配服务**，并提供一个网页管理台用于创建、编辑、发布与预览服务。

本文档面向**客户端开发人员**：教你如何登录管理台、创建并发布服务，以及如何在自己的应用（Web / 桌面 / 移动）里消费这些服务。

> 服务端实现细节不在本文档范围内。你只需要关心：调哪个 URL、传什么参数、拿到什么响应。

## 两个世界：管理台 vs 服务消费

```
http://<host>:<port>/gisserver
│
├── 管理台（需登录 /console/*）
│     ├── /login                登录（SM2 / 明文）
│     ├── /console              服务管理 + 场景管理（JSON / HTML）
│     └── /console/geocoding/*  地址库管理
│
└── 服务消费（公开，无需鉴权）
      ├── /<type>server/{name}            标准 OGC / 瓦片 / 3D 服务
      │     例：/wmsserver/china  /wfsserver/china_wfs
      │           /tmsserver/china_tms  /c3dserver/my3d
      ├── /rest/...                        ArcGIS 兼容 REST
      └── /dataserver /mpsserver /markserver /symbol /style /public/scene /temp   工具类
```

**核心心智模型**：管理台里"创建服务"→ 得到一个服务 `name`；发布后，任何客户端都可用 `/{type}server/{name}` 消费它。管理台只是"生产"服务的工具，消费接口才是客户端真正要对接的东西。

## 文档索引

| 文档 | 内容 |
|------|------|
| [console.md](./console.md) | **管理台 API（`/console`）**：登录鉴权、服务增删改查、启停、场景管理、地址库管理。以管理台页面操作为主线 |
| [services.md](./services.md) | 消费地图/要素/分析服务：WMS / WCS / WFS / WNS / ODS |
| [tiles-3d.md](./tiles-3d.md) | 消费瓦片与 3D 服务：TMS / WMTS / C3D / CTS / S4D |
| [rest-arcgis.md](./rest-arcgis.md) | 消费 ArcGIS 兼容 REST（`/rest/*`）：Map/Feature/Tile/Image/Geometry/Geocode |
| [tools.md](./tools.md) | 工具类接口：数据导入、地图打印、批量标注、符号图标、样式预览、公开场景 |

## 客户端开发快速开始

### 1. 基础约定

- **上下文路径**：默认 `/gisserver`。下文所有路径均相对于它，完整 URL 形如 `http://<host>:<port>/gisserver/<path>`。
- **编码**：文本类接口（OGC 各服务、`/rest`、`/console`、`/markserver` 等）按 UTF-8 处理；个别工具接口以其响应声明的字符集为准。
- **HTTP 方法**：绝大多数接口同时支持 GET 与 POST。OGC 服务以 GET（KVP 查询串）为主。
- **参数大小写**：动态服务（`/<type>server/*`）的参数名大小写不敏感（`layers`/`LAYERS`/`Layers` 等价）；ArcGIS REST 的**查询串**参数不敏感，但 POST 表单字段名大小写敏感。
- **跨域**：主要入口（服务分发、`/rest`、`/console`、`/mpsserver`、`/markserver`、`/temp/*`）均自动附带 CORS 响应头，可直接在浏览器跨域调用：

  ```
  Access-Control-Allow-Origin: <origin>   (无 Origin 时回 *)
  Access-Control-Allow-Credentials: true
  Access-Control-Allow-Methods: HEAD, OPTIONS, GET, POST
  XDomainRequestAllowed: 1
  ```

  > `/rest` 例外：固定返回 `Access-Control-Allow-Origin: *`（不随 Origin 回显）。`/console` 的 CORS 头仅出现在 JSON（`f=json`）与 `OPTIONS` 响应上。

- **JSONP**：仅 `/rest/*` 生效。GET 请求带 `callback=函数名` 时，`application/json` 响应会被包裹为 `函数名({...});`，Content-Type 改为 `application/x-javascript`。

### 2. 登录管理台

只有 `/console/*` 需要登录（且要求 `admin` 角色）。登录有**加密（SM2）**与**明文**两种方式，二选一：

**(a) 加密登录（推荐，公网使用）** —— 前端用 `sm2.doEncrypt(password, key, 1)` 加密密码后再提交：

```js
// 1) 取 SM2 公钥
$.getJSON('/gisserver/login', function (data) {
  // 2) 加密密码（mode=1 即 C1C3C2 编码，与内置 sm2.js 配套）
  var encrypted = sm2.doEncrypt($('#password').val(), data.key, 1);
  // 3) 提交登录
  $.post('/gisserver/login', { username: 'admin', password: encrypted, f: 'json' },
    function (res) { /* res.sessionid 或 res.error === 90000 */ });
});
```

**(b) 明文登录（内网 / 可信环境）** —— 提交 `plain=true`，密码不经 SM2 加密、直接以明文发送：

```js
$.post('/gisserver/login',
  { username: 'admin', password: 'admin', plain: 'true', f: 'json' },
  function (res) { /* res.sessionid 或 res.error === 90000 */ });
```

> 两种方式任选其一，成功后均返回会话标识。也可不先取公钥，直接以明文方式（`plain=true`）登录。

- `GET /login` → `{ "key": "<SM2 公钥>" }`；带 `?plain=true` 时等价于执行一次 POST 登录。
- `POST /login`（`f=json`）→ 成功 `{ "sessionid": "<JSESSIONID>" }`；失败 `{ "error": 90000, "message": "auth fail" }`。
- 不带 `f=json` 时成功会 302 跳转 `/console`。
- 会话 Cookie 为标准的 **`JSESSIONID`**。
- 默认管理员密码为 `admin`（首次部署后请及时修改）。
- 退出：请求 `/console/*` 时带查询串 `logout=1` → 会话失效并返回 401。

> 明文方式密码在网络上裸传，**仅建议在内网可信环境使用**；公网请用加密方式。

### 3. 创建并发布一个服务

在管理台里，创建服务的本质是一次 `multipart/form-data` 的表单 POST 到 `/console`：

```
POST /gisserver/console
  method=create            // 或 create,start：创建并立即启动
  type=WMS                 // 服务类型，创建时大写
  name=china               // 服务名（客户端 URL 里用它）
  title=全国底图            // 标题
  group=                   // 分组（可空）
  path=<上传的 .edp 文件>   // 数据源 / 部署文件
```

> 数据文件字段名随类型不同：WMS / WFS / WNS 等用 `path`，TMS / CTS / C3D / WCS / S4D 等瓦片 / 3D 类型用 `file`（字段与可选参数详见 [console.md](./console.md#创建服务methodcreate)）。

创建成功后，客户端即可访问 `http://<host>:<port>/gisserver/wmsserver/china?...`。各类型的创建/编辑表单字段见 [console.md](./console.md#创建服务methodcreate)。

### 4. 在客户端消费服务

```js
// OGC WMS 出图（直接作 <img> 或 js 请求）
'/gisserver/wmsserver/china?SERVICE=WMS&REQUEST=GetMap' +
'&LAYERS=bou1_4l&STYLES=&CRS=EPSG:4326' +
'&BBOX=73,18,135,54&WIDTH=800&HEIGHT=600&FORMAT=image/png'

// ArcGIS REST 要素查询（返回 JSON，支持 callback 做 JSONP）
'/gisserver/rest/services/china_wfs/FeatureServer/0/query' +
'?where=1=1&outFields=*&f=json'
```

## 服务类型与 URL 前缀总表

创建服务时选择类型；发布后按下表的前缀消费。`{name}` 即你在管理台填写的服务名。

| 类型 | 创建时 `type` | 消费 URL 前缀 | 说明 | 消费文档 |
|------|------|----------|------|------|
| WMS | `WMS` | `/wmsserver/{name}` | OGC 地图服务 | [services.md#wms](./services.md#wms) |
| WCS | `WCS` | `/wcsserver/{name}` | 栅格/覆盖服务（WMS 风格 + WMTS） | [services.md#wcs](./services.md#wcs) |
| WFS | `WFS` | `/wfsserver/{name}` | OGC 要素服务 | [services.md#wfs](./services.md#wfs) |
| WNS | `WNS` | `/wnsserver/{name}` | 网络分析服务 | [services.md#wns](./services.md#wns) |
| ODS | `ODS` | `/odsserver/{name}` | OpenDRIVE 道路数据（要素查询 + 路径规划） | [services.md#ods](./services.md#ods) |
| TMS | `TMS` | `/tmsserver/{name}` | 瓦片 + WMTS + TileJSON | [tiles-3d.md#tms](./tiles-3d.md#tms) |
| C3D | `C3D` | `/c3dserver/{name}` | 3D Tiles 服务 | [tiles-3d.md#c3d](./tiles-3d.md#c3d) |
| CTS | `CTS` | `/ctsserver/{name}` | 地形/高程瓦片（含 TMS 接口） | [tiles-3d.md#cts](./tiles-3d.md#cts) |
| S4D | `S4D` | `/s4dserver/{name}` | 时序 3D / 地形分析 | [tiles-3d.md#s4d](./tiles-3d.md#s4d) |

> 若某服务未部署，对应前缀下的请求会返回 `ServiceExceptionReport` 异常（`Service:{name} is not found`；已停止则为 `is not running`）。

此外，**WMS / WFS / TMS 服务**还会自动获得 ArcGIS 兼容入口：WMS/TMS 在 `/rest/services/{name}/MapServer`，WFS 在 `/rest/services/{name}/FeatureServer`；另有固定的 `/rest/services/Geometry/GeometryServer`、`/rest/services/Locators/{name}/GeocodeServer`，以及 WCS 覆盖的 `/rest/services/{name}/{coverageName}/ImageServer`。详见 [rest-arcgis.md](./rest-arcgis.md)。

## 响应格式约定

不同入口使用不同的 JSON 包装，客户端需分别解析：

**(a) 部分 JSON 型接口（如 S4D 分析接口）的包装**

```json
// 成功
{ "code": "200", "msg": "success", "data": { ... } }
// 失败
{ "code": "500", "msg": "错误信息" }
```

> 标准 OGC / 瓦片接口（WMS、WFS、TMS 等）直接返回 XML / 图片 / 瓦片二进制，**不套此包装**；ArcGIS REST 见 (d)。

**(b) 管理台 `/console` 包装**：`{ "error": 0, ... }` 表示成功，`{ "error": 10000, "message": "..." }` 表示失败。

**(c) OGC 异常**（Content-Type `application/xml`）：

```xml
<?xml version='1.0' encoding="UTF-8"?>
<ServiceExceptionReport version="1.3.0"
    xmlns="http://www.opengis.net/ogc">
  <ServiceException code="...">错误信息</ServiceException>
</ServiceExceptionReport>
```

**(d) ArcGIS REST**：直接返回 ArcGIS JSON（普遍含 `currentVersion: "10.01"`），错误时返回 ArcGIS 风格的 `{ "error": { "code", "message", ... } }`。

## 缓存与协商

- 瓦片、导出图片响应普遍带 `Last-Modified`、`Cache-Control`，部分带 `ETag`；客户端可用 `If-Modified-Since` / `If-None-Match` 协商，命中时服务端返回 **304**（无实体）。
- 典型缓存时长：普通瓦片 `max-age=60`；WMTS `GetCapabilities` `max-age=600`；符号/图标 `max-age=600`。
