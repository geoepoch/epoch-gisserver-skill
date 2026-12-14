# 工具类接口（导入 / 打印 / 标注 / 符号 / 样式 / 公开场景）

这些是围绕数据的辅助接口，路径固定。**除 `/console/*` 外均无需鉴权**，可直接在客户端调用。

| 路径 | 用途 | 认证 |
|------|------|------|
| `/dataserver/*` | 数据导入（shp / excel → 空间库） | 否 |
| `/mpsserver/*` | 地图打印（提交 JSON 作业 → 取图） | 否 |
| `/markserver/*` | 批量地址匹配 → 点标注 TSV | 否 |
| `/symbol/icon` | 生成 32×32 图例图标 PNG | 否 |
| `/symbol/graphic` | 图标文件读取 / 上传 | 否 |
| `/style/preview` | 样式符号 / 注记预览 PNG | 否 |
| `/public/scene` | 公开 3D 场景 JSON（按 32 位 id） | 否 |

> ⚠️ 这些接口无鉴权，生产环境应通过容器层 / 反向代理限制访问来源。

---

<a id="import"></a>
## 数据导入（`/dataserver/*`）

把 Shapefile / Excel 导入空间数据库，供后续发布为 WFS 等服务。管理页为 `/service/import.jsp`。

### `POST /dataserver/import`

两种提交方式：

**(a) multipart 上传本地文件**（推荐，配合进度轮询）

文件字段：`shapefile`（`.shp`）、`dbasefile`（`.dbf`）、`excelfile`（`.xls`/`.xlsx`）。

**(b) 远程文件 URL（当前不可用）**

不经上传、直接给 `shapefile` / `dbasefile` / `excelfile` 填远程 HTTP 地址的方式**无法正常工作**：服务端会在下载前先做空文件校验，直接返回 `{ "code":"1", "message":"IO error shapefile is empty" }`。请改用 (a) 的 multipart 上传。无论哪种方式，`url` 始终是 JDBC 连接串（见下表）。

**表单字段：**

| 字段 | 说明 |
|------|------|
| `url` | JDBC URL，如 `jdbc:mysql://localhost:3306/dbname` |
| `driver` | JDBC 驱动类（MySQL / Oracle / SQLServer / Sybase / PostgreSQL） |
| `username` / `password` | 数据库账号 |
| `buildSpatialDB` | `true`/`false`：是否自动初始化空间库 |
| `name` | 目标表/数据集名称 |
| `shapefile` / `dbasefile` | Shape 文件与其属性表 |
| `excelfile` | Excel 文件 |
| `geoFields` | 几何字段：单字段时，点为 `lng,lat`、线/面为 `x1,y1,x2,y2,...`；双字段为经度列名,纬度列名（按表格列左右顺序取 x=lng、y=lat） |
| `geoType` | `POINT` / `LINESTRING` / `POLYGON`（Excel 用） |
| `charset` | 字符集，如 `GBK`、`UTF-8` |
| `srs` | 坐标系（可选） |
| `action` | `create`（新建表，缺省）/ `recreate`（删重建）/ `append`（追加）；其它值报错 |

返回 `ImportResponse` JSON：`{ "code", "message", "total"?, "number"?, "bbox"?, "srs"? }`。错误时 `{ "code", "message" }`：请求/上传/IO 类错误 `code = "1"`，导入失败为 `101`（读取）/ `102`（写入）/ `201`（连接）/ `202`（初始化）/ `203`（库不存在）/ `204`（要素已存在）/ `205`（要素不存在）/ `206`（建表/写要素失败）/ `207`（元数据不匹配）。

### `GET /dataserver/status`（进度轮询）

上传/导入是异步的，进度存在服务端会话中。客户端提交后应**轮询**此接口：

```json
{ "action": "transfer", "status": "processing", "progress": "45%", "message": "", "total": 100, "successed": 45 }
```

字段含义（与 `import.jsp` 的轮询逻辑一致）：

| 字段 | 值 | 含义 |
|------|------|------|
| `action` | `transfer` | 文件上传阶段 |
| | `import` | 入库阶段 |
| `status` | `started` / `processing`（初始可能为空） | 进行中，继续轮询 |
| | `finished` | 阶段结束（`transfer` 结束后出现；`import` 阶段也会瞬时出现，终态以 `success` 为准） |
| | `success` | 全部完成（仅 `import` 阶段出现） |
| | `error` | 出错，读取 `message` |
| `progress` | 如 `"45%"` | 可直接用于进度条宽度 |
| `total` / `successed` | 整数 | 总进度量 / 已完成量 |
| `message` | 文本 | 错误时的提示 |

轮询示例：
```js
function poll() {
  $.getJSON('/gisserver/dataserver/status', function (d) {
    if (d.status === 'error')   { /* 显示 d.message */ return; }
    if (d.status === 'success') { /* 完成 */ return; }
    /* 更新进度条为 d.progress */ setTimeout(poll, 200);
  });
}
```

> 无进度时 `status` 返回 `{}`。进度依赖会话（Cookie），请保持同一个 `JSESSIONID`。

---

<a id="mpserver"></a>
## 地图打印（`/mpsserver/*`）

提交打印作业 → 拿作业 URL → 取渲染图片。服务端为单线程队列，单作业超时约 60s。

### `POST /mpsserver`

请求体为 JSON 打印作业：

```json
{
  "width": 1024, "height": 768, "format": "png",
  "map": {
    "minx": 73, "miny": 18, "maxx": 135, "maxy": 54, "srs": "EPSG:4326",
    "layers": [ { "type": "wms", "name": "china" } ]
  }
}
```

响应 `text/plain`：作业 URL `http://host/gisserver/mpsserver/<id>`。

### `GET /mpsserver/{id}`

按 id 渲染并返回图片（`Content-Type` = 作业 `format`）；找不到 → 404。

```js
// 提交 → 取图
$.ajax({ url: '/gisserver/mpsserver', method: 'POST', contentType: 'application/json',
         data: JSON.stringify(job) })
 .done(function (jobUrl) { $('#preview').attr('src', jobUrl); });
```

---

<a id="markserver"></a>
## 批量标注（`/markserver/*`）

把一批地址文本地理编码为点标注，输出 TSV。管理页见「数据导入」相邻入口。

### `POST /markserver`

请求体 JSON（`MarkRequest`）：`text`、`icon`、`iconSize`、`iconOffset`、`title`、`desc`、`crs`。请求存于会话，响应 `text/plain`：`http://host/gisserver/markserver/<md5>`。

### `GET /markserver/{md5}`

执行地址匹配，返回 `text/plain` 的 **TSV**：

```
point	title	description	icon[	iconSize][	iconOffset]
34.27,108.95	标题	描述	mark.png
```

`point` 列为 **`纬度,经度`（y,x）**。无会话 → 404。

> GET 的实际结果取自会话（`JSESSIONID`），而非 URL 中的 `{md5}`；请沿用 POST 时同一会话请求。

---

<a id="symbol-icon"></a>
## 符号图标（`/symbol/icon`）

`GET|POST /symbol/icon?s={suite}&t={template}` → `image/png`（32×32 图例图标），`Cache-Control: max-age=600`。可直接作图层图例的 `<img src>`。

## 图标文件（`/symbol/graphic`）

- `GET ?n={service}&f={file}`：返回已上传文件的原始字节。`f` 须用 **POST 上传后回显的值**（末尾看似扩展名的一段会被去掉以定位实际文件），传裸文件名会找不到。
- `GET ?s=&t=&v=`：返回模板变量的内联 base64 默认图形（按其格式，`max-age=600`）。
- `POST`（multipart，字段 `n,l,s,t,v` + 文件 `f`）：上传自定义图形，保存后回显 `filename + "." + 当前毫秒`。

---

<a id="style-preview"></a>
## 样式预览（`/style/preview`）

`GET|POST /style/preview` 生成样式符号 / 注记预览 PNG（`image/png`，`max-age=600`）。

| 参数 | 说明 |
|------|------|
| `name` | 服务名 |
| `s` / `t` | 样式套件 / 模板 |
| `t.v.<varName>` | 模板变量值（图形变量从上传文件解析） |
| `geometryType` | 几何类型（int） |
| `l.f` / `l.f.f` / `l.f.w` / `l.f.i` / `l.f.s` | 注记字体族 / 粗细 / 斜体 / 字号 |
| `l.c` | 颜色 |
| `l.p.p` | 点锚点（`lt`\|`t`\|`rt`\|`lc`\|`c`\|`rc`\|`lb`\|`b`\|`rb`），`l.p.p.o` 偏移 |
| `l.l.p` | 线位置（`t`\|`m`\|`b`） |

这是 `setStyle.jsp` 实时预览所用的接口；参数与 [console.md 的 setStyle](./console.md#action-setstyle设置图层样式) 一致。

---

## 公开场景（`/public/scene`）

`GET /public/scene?id={32位十六进制}` → 读取该场景并返回白名单 JSON：

```json
{ "error": 0, "id": "...", "name": "...", "description": "...", "scene": {...}, "updatedAt": 1736121600000 }
```

- `id` 不符合 `[0-9a-fA-F]{32}` → 404。
- `Cache-Control: public, max-age=60`。
- 无需认证，适合在公开页面嵌入只读 3D 场景。

场景的制作与保存见 [console.md#场景管理](./console.md#场景管理)。
