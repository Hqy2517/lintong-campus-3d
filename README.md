# 西安工程大学临潼校区 · Lintong Campus, Xi’an Polytechnic University

[中文](#中文) · [English](#english) · [打开校园地图 / Explore the campus](https://huangqianyi2517.github.io/lintong-campus-3d/)

## 中文

**乐天出品 · Blender 模型 V4.4 / 网页第 8 版**  
独立制作的校园地图与三维漫游，非学校官网。试着搜索「南环操场」，点选「骊霞体育场 · 南环操场」，就能对照俯视图和跑道近景，或从附近道路开始步行。

### Blender 建模说明

- **布局与尺度**：以[校方校园地图](https://www.xpu.edu.cn/xue_xiao_gai_kuang/xydt.htm)为布局依据，结合[校园实景](https://jw.xpu.edu.cn/info/1109/2051.htm)、[规划资料](https://www.xpu.edu.cn/info/1142/29211.htm)、[© OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)的地图数据及校内使用者反馈，估算道路、楼栋和场地的位置与比例。高度、门窗、台阶和绿化并非逐项实测。
- **从北门到图书馆**：镜池两侧以石铺平台和实体台阶衔接。图书馆南侧的《问极·仰》根据单张照片重建，背面和比例为推估。V4.4 调整了南环操场两端弧线，并沿车道复查绿篱、树干和灯座，减少地面重叠。
- **材质与光照**：砖墙、石板、沥青、树皮和叶片使用 [Poly Haven](https://polyhaven.com/license) 的 CC0 素材，不是校内实物扫描。近景表现石缝和粗糙度，网页使用轻量树木实例。夜景模拟暖色路灯在路面的明暗变化，不代表实测照度。北门贴图、远景地形等各有来源及使用条件，见网页「关于模型」；请保留相应署名、免责声明及 [Three.js 许可](./three-license.txt)。

### 网页体系与操作

1. **校园导航**：首次打开是夏日俯视图，放大显示楼名，点选后推近并显示地点卡。选起终点后再点「开始导航」，蓝线才会出现；黄色是车道标线。路线沿模型中的道路和广场铺装，止于地点附近。
2. **三维漫游与第一人称**：旋转、平移或缩放模型；选择「步行探索」从七星大道出发，也可从楼外开始。用 `WASD`、方向键或手机屏幕按钮移动，拖动环顾，按 `Esc` 退出。步行只限室外。三维模式提供日间四季和独立的夏季夜景；渲染图集展示固定机位。
3. **适用范围**：距离和时间为估算，不提供 GPS、实时通行状态或无障碍路线。门禁和场地开放情况以现场为准。

### 静态资源与加载

网站由仓库根目录的发布文件直接运行，不需要后端或构建步骤。这里列出的是网页产物，不是 Blender 工程或打包工具源码。

| 文件 | 用途 |
| --- | --- |
| `index.html`、`view.css`、`walk.css` | 页面入口、地图界面和步行控件 |
| `tour.js` | 打包后的 Three.js 渲染、地点搜索、路径规划及交互逻辑 |
| `plan.webp`、`aerial.webp`、`southring.webp` 等 | 平面底图、鸟瞰和局部渲染；其余 WebP 还包含植被等贴图 |
| `campus.bin`、`faces.bin` | 压缩的 GLB 场景和用于点选的面标识 |
| `ground.bin`、`radiance.bin` | 地面与光照着色数据 |

浏览器先显示地图，再通过同源相对路径读取三维资源。`tour.js` 使用 `DecompressionStream` 解压 `.bin`，再交由 WebGL 绘制。请按原始字节提供这些文件，不要把内部 gzip 包装误标成 HTTP 的 `Content-Encoding: gzip`。不支持三维渲染时可使用地图和图集。

### 本地预览与发布

在含 `index.html` 的仓库根目录运行以下命令（Windows 也可用 `py -3` 替代 `python3`），访问 <http://127.0.0.1:8000/>。请勿直接双击 HTML，`file://` 可能会阻止资源请求。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

在 **Settings → Pages → Deploy from a branch** 选择 `main` 和 `/(root)`。保持文件名大小写及相对路径不变。更新模型时，同步导出场景、面标识、着色数据、地图与受影响的特写，核对点位和路线，并更新资源版本参数。推送后等待 Pages 构建完成，再从项目网址检查首页、南环操场定位和室外步行。

## English

**Produced by Letian (乐天出品) · Blender model V4.4 / Web release 8**  
This independent map and 3D tour is not an official university website. To see the latest track layout, search for `南环操场` and select `骊霞体育场 · 南环操场`. Compare the overhead map with the close-up rendering, or start a walk on the road beside the track.

### Modeling the campus in Blender

- **Layout and scale.** The [university campus map](https://www.xpu.edu.cn/xue_xiao_gai_kuang/xydt.htm) provided the layout. [Campus photographs](https://jw.xpu.edu.cn/info/1109/2051.htm), [planning documents](https://www.xpu.edu.cn/info/1142/29211.htm), map data from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright), and feedback from people on campus helped establish the relative positions and proportions of roads, buildings and grounds. Building heights, doors, windows, steps and planting are approximations rather than survey data.
- **From the north gate to the library.** Stone terraces and modeled flights of steps run along both sides of the reflecting pools. The sculpture *问极·仰*, south of the library, was reconstructed from one photograph. Its proportions and rear view are inferred. V4.4 reshaped the bends at both ends of the southern track and checked roadside hedges, tree trunks and lamp bases for overlaps with the pavement.
- **Materials and lighting.** Brick, paving, asphalt, bark and foliage use CC0 assets from [Poly Haven](https://polyhaven.com/license), not scans taken on campus. Close views show joints and variations in roughness. The web scene reuses lightweight tree instances. Pools of warm streetlight are simulated, not measured. The north gate textures and distant terrain have separate credits and terms in the site's About panel (`关于模型`). Retain the relevant credits, disclaimers and [Three.js license](./three-license.txt).

### Web interface and controls

1. **Campus map.** The tour opens on a summer daytime map. Zoom in to reveal building names, then select a location to move closer and open its card. Choose a start and destination and press `开始导航` to draw a blue route. Yellow lines are road markings. Routes follow modeled roads and paved plazas and end near the destination.
2. **3D and first-person views.** Orbit, pan and zoom, or choose `步行探索` to start on Qixing Avenue. You can also start outside a selected building. Move with `WASD`, the arrow keys or the on-screen mobile controls. Drag to look around and press `Esc` to exit. Walking is outdoors only. The 3D views offer four daytime seasons and a separate summer night scene. The gallery shows fixed-camera renders.
3. **Limitations.** Distances and walking times are estimates. The map does not provide GPS positioning, live access information or accessible routing. Follow signs on site for gate and facility access.

### Static files and loading sequence

The website runs directly from the published files in the repository root. No backend or build step is required. The files below are web assets, not the editable Blender project or the tools used to build the release.

| Files | Purpose |
| --- | --- |
| `index.html`, `view.css`, `walk.css` | Entry page, map interface and walking controls |
| `tour.js` | Bundled Three.js renderer, search, routing and interaction logic |
| `plan.webp`, `aerial.webp`, `southring.webp` and others | Base map, aerial views and detail renders; other WebP files include foliage textures |
| `campus.bin`, `faces.bin` | Compressed GLB scene and face identifiers for picking locations |
| `ground.bin`, `radiance.bin` | Ground and lighting data for shading |

The browser displays the map first and fetches the 3D assets using relative URLs on the same origin. `tour.js` decompresses the `.bin` files with `DecompressionStream` before WebGL renders the scene. Serve these files byte for byte. Do not label their internal gzip payload as HTTP `Content-Encoding: gzip`. The map and gallery remain useful on devices without 3D rendering support.

### Local preview and GitHub Pages

Run this command from the repository root containing `index.html` and open <http://127.0.0.1:8000/>. On Windows, `py -3` can replace `python3`. Opening the HTML file directly with `file://` may block asset requests.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Under **Settings → Pages → Deploy from a branch**, select `main` and `/(root)`. Preserve filename case and relative paths. When revising the model, export the scene, face identifiers, shading data, map and affected close-ups together. Check locations and routes, and update the asset version parameters. After pushing, wait for the Pages build to finish, then verify the landing page, southern track search and outdoor walking at the project URL.
