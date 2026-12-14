# 管理台 API（`/console`）

管理台是"生产服务"的地方：登录后创建/编辑/发布服务，管理地址库，制作 3D 场景。它的本质是一组围绕 `/console` 的 HTTP 接口，**同时**服务于内置网页表单（表单直接 POST）和你自己的自动化脚本（用 `f=json` 取 JSON）。

> 服务消费接口（`/<type>server/*`、`/rest/*`、工具类接口）无需登录。管理台接口的登录校验范围见[鉴权范围与退出](#鉴权范围与退出)。

## 管理台页面导航

下表是内置管理页与它们实际调用的接口。你可以直接在浏览器打开这些页面，也可以按右侧接口自行实现管理界面。

| 页面 | 路径 | 调用的接口 |
|------|------|------|
| 登录 | `/login` | `GET /login` 取公钥 → `POST /login` |
| 服务管理台 | `/console` | `GET /console?method=list&f=json` |
| 新建服务（各类型） | `/service/create{wms,wfs,wcs,wns,tms,cts,ods,s4d,c3d}.jsp` | `POST /console` `method=create`（multipart） |
| 编辑服务（各类型） | `/service/edit{wms,wfs,...}.jsp` | `POST /console` `method=edit` / `method=modify` |
| 图层样式 | `/service/setStyle.jsp` | `POST /console` `method=modify&action=setStyle` |
| 数据导入 | `/service/import.jsp` | `POST /dataserver/import`，轮询 `GET /dataserver/status`（见 [tools.md](./tools.md#import)） |
| 地址库管理 | `/service/locators.jsp` | `GET /console/geocoding/list` 等 |
| 3D 场景构建器 | `/builder/index.html#/app-3d` | `POST /console`（场景保存），详见[场景管理](#场景管理) |
| 服务消费示例 | `/service/{ogc,rest,tms,...}.jsp` | 演示各服务 URL 的调用方式 |

---

## 登录与鉴权

### `GET /login`

返回 `{ "key": "<SM2 公钥 Hex>" }`，加密登录时用它加密密码后提交。

- 带 `?plain=true` 时等价于执行一次 POST 登录（见下）。

### `POST /login`

| 参数 | 说明 |
|------|------|
| `username` | 用户名（必填，缺失将导致登录失败） |
| `password` | **SM2 加密后的密码**（`plain=true` 时为明文） |
| `plain` | `true` 时密码按明文提交（内网/构建器用） |
| `f` | 值为 `json`（不区分大小写）时返回 JSON |

登录有两种方式，任选其一，成功后均建立会话：

- **加密（推荐）**：先 `GET /login` 取公钥，`password` 传经 `sm2.doEncrypt(pwd, key, 1)` 加密的密文。
- **明文**：`plain=true`，`password` 直接传明文。也可不先取公钥，直接以此方式登录。

- `f=json` → `{ "sessionid": "<JSESSIONID>" }`；失败 `{ "error": 90000, "message": "auth fail" }`。
- 否则 → 302 重定向到 `/console`。

会话 Cookie 为标准的 **`JSESSIONID`**（无自定义名）。之后访问 `/console/*` **子路径**需带此 Cookie（精确路径 `/console` 不在该校验范围内，见[鉴权范围与退出](#鉴权范围与退出)）。

前端加密示例（与内置 `sm2.js` 配套）：

```js
$.getJSON('./login', function (data) {
  $('#password').val(sm2.doEncrypt($('#password').val(), data.key, 1));
  $('#login').submit();
});
```

明文登录示例：

```js
$.post('./login', { username: 'admin', password: 'admin', plain: 'true', f: 'json' },
  function (res) { /* res.sessionid 或 res.error === 90000 */ });
```

### `GET|POST /chgpass`（需登录态）

| 参数 | 说明 |
|------|------|
| `old` / `new1` / `new2` | 旧密码、新密码、确认密码 |
| `plain` | `true` 时旧/新密码按明文提交（否则为 SM2 密文） |

校验旧密码后更新为新密码，转发到结果页面显示。

### 用户存储

用户存于 `WEB-INF/services/Users.xml`，密码以**不可逆哈希**形式存储，`roles` 为逗号分隔角色：

```xml
<users>
  <user username="admin" password="<密码哈希>" roles="admin" />
</users>
```

默认管理员密码为 `admin`。文件修改后自动重载（**仅当部署配置了 `CONFIG_MONITOR_PERIOD`** 时生效）。

### 鉴权范围与退出

- 登录校验（需用户具备 `admin` 角色）绑定在 **`/console/*` 子路径**上（如 `/console/geocoding/*`）。
- **精确路径 `/console`**（`method=` 管理操作：list/create/edit/start/stop/remove 等）**不匹配** `/console/*`，因此**不经过**上述登录校验。
- 查询串带 `logout=1` → 会话失效并返回 401。
- `OPTIONS` 预检直接放行（仅返回 CORS）。
- 未登录访问 `/console/*` 会被重定向到 `/login.jsp`。

---

## `/console` 接口总览

入口：`GET|POST /console`。公共参数：

| 参数 | 说明 |
|------|------|
| `method` | 操作名（默认 `list`） |
| `f` | 值为 `json` 时返回 JSON，否则渲染管理页面 HTML |
| `name` | 服务名 |
| `group` | 分组 |
| `type` | 服务类型（创建时**大写** `WMS`；编辑/modify 时**小写** `wms`） |

响应包装：成功 `{ "error": 0, ... }`；失败 `{ "error": 10000, "message": "..." }`。

| `method` | 作用 |
|----------|------|
| `list` | 服务列表 |
| `view` | 查看单个服务 |
| `props` | 读取服务属性 |
| `create` / `create,start` | 创建服务（可同时启动） |
| `edit` | 保存服务属性 |
| `modify` | 图层/样式/模型/数据操作（`action=addLayer\|setStyle\|updateModels\|importData\|deleteData`） |
| `start` / `stop` | 启动 / 停止服务 |
| `remove` | 删除服务 |
| `toedit` | 跳转到对应编辑页 |
| `reg` | 许可证 / 序列号 |
| `scenelist` / `sceneget` / `scenesave` / `sceneremove` | 3D 场景管理 |

### `method=list` 服务列表

`GET /console?method=list&f=json[&group=...][&type=...][&e=t]`

```json
{
  "error": 0,
  "servers": [
    {
      "name": "china",
      "status": "running",
      "type": "WMS",
      "title": "全国底图",
      "abstract": "...",
      "created": 1736121600000,
      "group": "",
      "info": { } ,
      "extent": { "srs": "EPSG:4326", "bounds": [73, 18, 135, 54] }
    }
  ]
}
```

字段说明：

- `status`：`"running"`（运行中）或 `"stoped"`（已停止，原样拼写）。
- `created`：创建时间，**epoch 毫秒（数字）**。
- `info`：若属性为合法 JSON 则解析为对象，否则为字符串；属性为空时该字段可能整体省略。
- `extent`：`{ "srs", "bounds":[minx,miny,maxx,maxy] }`，**仅当请求带 `e=t` 且服务有范围时**返回。
- 过滤：可加 `type=WMS`（忽略大小写）与 `group=...` 过滤列表。

### `method=view` / `method=props`

- `method=view` 主要供管理页面渲染使用，不是独立的 JSON 数据接口；需要单个服务的属性请用 `props`。
- `GET /console?method=props&type=wms&name=china&f=json` → `{ "error":0, "group":"...", "props":{ "Title":"...", "MaxWidth":"...", ... }, "tmsSrvs":[...] }`。`props` 是**属性名→值**的对象（如 `Title`、`Abstract`、`TilePath`、`MaxFeature` 等，按类型不同）；`tmsSrvs` 仅在 `type=tms` 时返回。

---

## 创建服务（`method=create`）

表单直接 `POST /console`，`enctype=multipart/form-data`：

```
method=create           // 或 create,start —— 创建并立即启动
type=WMS                // 大写类型
name=china              // 服务名（唯一，客户端 URL 用它）
title=全国底图
group=                  // 可空
path=<上传数据文件>       // 部分表单字段名写作 file
```

各类型额外字段：

| 类型 | 数据文件字段 | 额外字段 | 说明 |
|------|----------|----------|------|
| `WMS` | `path`（上传 `.edp`/`.mxl`）或 `file` | `andWFS=yes`、`andWNS=yes`、`layerLimit`、`maxWidth`、`maxHeight` | 上传地图工程文件；可同时发布 WFS / WNS |
| `WFS` | `path` 或 `file` | `andWNS=yes`、`andTMS=yes`、`maxFeature` | 要素服务；可同时发布 WNS / TMS |
| `WNS` | `path` 或 `file` | — | 网络分析 |
| `TMS` | `file`（上传）或 `path`（字符串路径 / `mongodb://`） | — | 预生成瓦片目录或压缩包 |
| `CTS` | `file` 或 `path` | — | 地形/高程瓦片包 |
| `WCS` | `file` 或 `path` | — | 栅格/覆盖数据 |
| `ODS` | `file` 或 `path` | — | OpenDRIVE 道路数据（`.xodr`） |
| `S4D` | `file` 或 `path` | `date`、`topReconstruction` | 按日期组织的数据目录 |
| `C3D` | `file` 或 `path` | 见下 | 3D 模型 |

> 联动发布开关的适用范围：`andWFS` 对 `WMS` 生效；`andWNS` 对 `WMS`/`WFS` 生效；`andTMS` 仅对 `WFS` 生效（同时发布为矢量瓦片 TMS）。

**C3D 创建字段**（依模型格式不同，页面会有所差异）：

| 字段 | 说明 |
|------|------|
| `datatype` | 数据类型：`KML` `OBJ` `GLTF` `SHP` `GEOJSON` `CITYJSON` `IFC` `OSG` `LAS` `PLY`（DAE 仅用于追加/更新模型，不在创建选项内） |
| `longitude` / `latitude` / `altitude` | 模型定位原点（经纬度/高度） |
| `heading` / `tilt` / `roll` | 模型朝向（航向 / 俯仰 / 翻滚） |
| `srs` | 坐标系 |
| `refine` | 细化（replace / additive 等，按类型） |
| `levels` | 拉伸层数（SHP 等） |
| `color` / `height` | 拉伸颜色 / 高度 |
| `primtiveMerge` | 图元合并（注意拼写为 `primtive`） |
| `quantize` | 量化压缩 |
| `gltfFormat` | GLTF 输出格式（IFC 等） |
| `locX` / `locY` / `locZ` | 局部偏移 |
| `reConstructTexture` | 重建纹理 |
| `topMeshSimplify` | 顶面网格简化 |

`type` 与 `datatype` 示例：GLTF 模型 → `type=C3D, datatype=GLTF`；CityGML → `type=C3D, datatype=CITYJSON`。当一次上传多个 `file` 时，会按点云（PMS）方式创建。

---

## 编辑服务（`method=edit`）

表单 `POST /console`，`type` 用小写（如 `wms`）：

```
method=edit
type=wms
name=china
title=全国底图
group=
abstract=...
```

各类型额外字段（所有类型都可带 `group`；`info` 非空时会被写入属性 `Info`）：

| 类型（小写） | 额外字段 |
|------|----------|
| `wms` | `title`、`abstract`、`layerLimit`、`maxWidth`、`maxHeight`、`antialias`（`true`/`false`）、`maxFeature`、`info` |
| `wfs` / `wns` | `title`、`maxFeature`、`info`（表单也会提交 `abstract`，但仅 `title`/`maxFeature`/`info`/`group` 落库） |
| `tms` | `title`、`abstract`、`path`（切片路径）、`link`、`cascade` |
| `cts` | `title`、`abstract`、`path`（切片路径）、`link` |
| `c3d` | `title`、`abstract`、`path`（切片路径）、`link`、`offsetX`、`offsetY`、`offsetZ` |
| `wcs` | `title`、`abstract`、`path`（数据路径）、`pattern` |
| `ods` | `title`、`abstract`、`path`（数据路径） |
| `s4d` | `title`、`abstract`、`path`（切片路径）；数据切片另见 `modify` 的 `importData`/`deleteData` |

> - `maxWidth` / `maxHeight` / `layerLimit` 必须为 ≥0 的整数。
> - **WMS 的切片路径有独立表单**：单独提交 `method=edit&type=wms&name=...&tilePath=...`（不带其它字段）。**只要请求里带了 `tilePath`，其余标题/上限等字段本次就不更新**——所以「编辑服务信息」与「编辑切片路径」应分两次提交。

**C3D 追加 / 更新模型**（在编辑页内，走 `modify`）：

| 字段 | 说明 |
|------|------|
| `datatype` | 追加模型的类型（同创建） |
| `file` | 上传的模型文件 |
| `path` | 或给出字符串路径 |
| `srs` / `longitude` / `latitude` / `altitude` | 定位 |
| `ids` | 要操作的模型 id 列表（更新/删除时） |

---

## 图层 / 样式 / 模型操作（`method=modify`）

`POST /console`，公共 `method=modify&action=...&type=<小写>&name=...`。不同 `action` 的成功响应形态不同：

| `action` | 适用类型 | 成功响应 |
|----------|----------|----------|
| `addLayer` | `wms` | 成功后**返回样式设置页（HTML）**，供继续配样式；不是 JSON |
| `setStyle` | `wms` | 数据表式 `{ "error":0, "message":"..." }`（`f=json` 时）；否则渲染列表页 |
| `updateModels` | `c3d` | `{ "result":"success", "updated"?, "deleted"? }`；失败 `{ "result":"fail", "message" }` |
| `importData` / `deleteData` | `s4d` | `{ "result":"success" }`；失败 `{ "result":"fail", "message" }` |

### `action=addLayer`（WMS 新增图层）

`enctype=multipart/form-data`：

| 字段 | 说明 |
|------|------|
| `layer` | 图层名称 |
| `title` | 图层标题 |
| `shpFile` | Shapefile（`.shp`） |
| `dbfFile` | 属性表（`.dbf`） |
| `suite` / `template` | 可选：进入样式页时预选的套件 / 模板 |

> 上传成功后自动跳转到该图层的样式设置页（`setStyle.jsp`），再通过 `action=setStyle` 提交样式。

### `action=setStyle`（设置图层样式）

`enctype=multipart/form-data`，仅 `type=wms`。**用 `save` 参数区分「预览」和「保存」**：

- **不带 `save`** → 预览：返回样式设置页（HTML），用当前参数渲染外观。
- **带 `save`**（任意非空值，如 `save=1`）→ 保存样式，随后更新服务。

| 字段 | 说明 |
|------|------|
| `name` / `type`（`wms`） / `layer` / `geometryType` | 目标服务、图层、几何类型（int） |
| `save` | 存在即保存；缺省为预览 |
| `minScale` / `maxScale` | 样式生效的比例尺范围 |
| `field`（可重复） | 图层字段列表 |
| `s` / `t` | 样式套件 / 模板名 |
| `t.v.<varName>` | 模板变量值（图形变量通过上传文件提供） |
| `l.f` | 注记字体族 |
| `l.f.f` / `l.f.s` / `l.f.w` / `l.f.i` | 字体粗细 / 字号 / 粗体(`w`) / 斜体(`i`) |
| `l.c` | 颜色（如 `#rrggbb`） |
| `l.p.p` | 点锚点：`lt`\|`t`\|`rt`\|`lc`\|`c`\|`rc`\|`lb`\|`b`\|`rb` |
| `l.p.p.o` | 点锚点偏移（整数） |
| `l.l.p` | 线位置：`t`\|`m`\|`b` |

> 实时预览通过 `GET /style/preview?...` 生成 PNG（见 [tools.md](./tools.md#style-preview)）。符号缩略图用 `GET /symbol/icon?s=&t=`，上传图形用 `POST /symbol/graphic`。

### `action=updateModels`（3D 模型增删改）

`POST /console` `method=modify&type=c3d&name=...&action=updateModels`，字段见上方「C3D 追加 / 更新模型」。返回 `{ "result":"success", "updated"?, "deleted"? }`。

### `action=importData` / `deleteData`（S4D 时序数据）

`POST /console` `method=modify&type=s4d&name=...&action=importData|deleteData`：

| 字段 | 说明 |
|------|------|
| `date` | 日期切片（`yyyy-MM-dd`） |
| `file` / `path` | `importData` 时的数据来源 |

---

## 启停与删除

| 接口 | 说明 |
|------|------|
| `GET /console?method=start&name=china&group=&f=json` | 启动 → `{error:0}` |
| `GET /console?method=stop&name=china&group=&f=json` | 停止 → `{error:0}` |
| `GET /console?method=remove&name=china&group=&f=json` | 删除 → `{error:0}` |
| `GET /console?method=toedit&type=wms&name=china&group=` | 跳转到编辑页（HTML，非 JSON） |

---

## 许可证 / 序列号（`method=reg`）

`GET|POST /console?method=reg&arg=<...>`，返回纯文本正文（**未显式声明 Content-Type**，不是 JSON）。`arg` 的首字符决定行为，其后一般为 `,` + 取值：

| `arg` 形如 | 行为 | 典型返回 |
|------|------|----------|
| `1` | 取本机机器码 | 机器码字符串 |
| `2,<序列号>` | 设置序列号 | `ture`（原文如此） |
| `3,<序列号>` | 按序列号校验是否已注册 | `ture` / `false` |
| `4,<序号>` | 按机器码 + 序号校验 | `true` / `false` |

> 返回值为纯文本，且部分分支原样输出 `ture`（拼写如此），客户端请按其实际返回内容判断。

---

## 场景管理

3D 场景（由 `/builder` 构建器制作）通过以下接口存取。管理台中「场景管理」模式即调用这些接口。

### `method=scenelist` 场景列表

`GET /console?method=scenelist&f=json`

```json
{
  "error": 0,
  "scenes": [
    {
      "id": "0123456789abcdef0123456789abcdef",
      "name": "城市三维",
      "description": "示例场景",
      "thumbnail": "data:image/png;base64,... 或 URL",
      "updatedAt": 1736121600000
    }
  ]
}
```

`scenes` 按场景**文件修改时间**倒序（通常与 `updatedAt` 一致）。`updatedAt` 为 **epoch 毫秒（数字）**。`id` 为 32 位十六进制字符串（新建时由服务端生成，字符集限于 `[a-zA-Z0-9_-]`）。

### `method=sceneget` 读取场景

`GET /console?method=sceneget&id=<id>&f=json`

- 成功 → `{ "error":0, "id", "name", "description", "scene", "thumbnail", "updatedAt" }`。`scene` 为场景对象（JSON）。
- 失败 → `{ "error":1, "message":"场景不存在" }`。

### `method=scenesave` 保存场景

`POST /console`

| 参数 | 说明 |
|------|------|
| `method` | `scenesave` |
| `f` | `json` |
| `id` | 编辑时传原 id；新建时留空（服务端自动生成 32 位 id） |
| `name` | 场景名称（**必填**，为空会返回错误） |
| `description` | 描述 |
| `scene` | **场景 JSON 字符串**（`JSON.stringify(scene对象)`） |
| `thumbnail` | 缩略图（base64 或 URL） |

- 成功 → `{ "error":0, "id":"<保存后的id>" }`（新建时用返回的 `id` 记录）。
- 失败 → `{ "error":1, "message":"..." }`。

### `method=sceneremove` 删除场景

`POST /console` `method=sceneremove&f=json&id=<id>`

- 成功 → `{ "error":0, "deleted":true }`。
- 失败 → `{ "error":1, "deleted":false, "message":"..." }`（文件不存在/删除失败）；若 `id` 为空，则返回 `{ "error":1, "message":"..." }`（**不含 `deleted`**）。

> 场景编辑流程：管理台用 iframe 内嵌 `/builder/index.html#/app-3d?mode=edit&sceneId=<id>`，构建器保存后通过 `postMessage` 把 `{id,name,description,scene,thumbnail}` 回传父页，由父页调用 `scenesave` 落库。分享链接为 `/builder/index.html#/app-3d?mode=view&sceneId=<id>`。

---

## 地址库管理（`/console/geocoding/*`）

地址库用于地址匹配（GeocodeServer）服务。管理页为 `/service/locators.jsp`。

### `GET /console/geocoding/list`

```json
{ "libraries": [ { "name": "全国地址", "categories": ["road", "poi"] } ] }
```

### `POST /console/geocoding/import`（multipart）

| 字段 | 说明 |
|------|------|
| `shapefile` / `dbasefile` | Shape 文件与其属性表 |
| `excelfile` | Excel 文件（`.xls`/`.xlsx`） |
| `name` | 地址库名称 |
| `category` | 地址类型 |
| `geoFields` | 几何字段：单字段为字段名（值形如 `x1,y1,...`）；双字段为 `f_lat,f_lng` |
| `geoType` | `POINT` / `LINESTRING` / `POLYGON` |
| `srs` | 坐标系（可选） |
| `addrFields` | 地址字段（可选，逗号分隔） |
| `charset` | 字符集（如 `GBK`、`UTF-8`） |
| `action` | `create`（新建）/ `update`（更新或添加，Shape 用）/ `append`（追加）；其它值报 `action is invalid` |

返回 `ImportResponse` JSON：`{ "code", "message", "total"?, "number"?, "bbox"?, "srs"? }`。

> 与 `/dataserver/import` 不同，地址库导入是**同步**的：请求会一直等到导入完成并直接返回 `ImportResponse`，**没有进度轮询**。

### `POST /console/geocoding/delete`

`name`、`category`（`category` 为空则删整库）→ `{ "code":"0"|"500", "message":"..." }`。

### `GET /console/geocoding/status`

保留接口（当前无返回内容）。

---

## 发布后：客户端如何消费

在管理台把服务 `start`（运行中）后，客户端访问对应前缀即可（**无需登录**）：

| 服务类型 | 消费入口 |
|----------|----------|
| WMS | `/wmsserver/{name}?SERVICE=WMS&REQUEST=GetMap&...` |
| WFS | `/wfsserver/{name}?SERVICE=WFS&REQUEST=GetFeature&...` |
| TMS | `/tmsserver/{name}/tile.json` 等 |
| C3D | `/c3dserver/{name}/tileset.json` |
| 任意 WMS/WFS/TMS | `/rest/services/{name}/...`（ArcGIS 兼容） |

具体参数见 [services.md](./services.md)、[tiles-3d.md](./tiles-3d.md)、[rest-arcgis.md](./rest-arcgis.md)。
