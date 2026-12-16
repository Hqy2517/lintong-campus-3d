# 西安工程大学临潼校区 · Lintong Campus, Xi’an Polytechnic University

[中文](#中文) · [English](#english) · [打开校园地图 / Explore the campus](https://huangqianyi2517.github.io/lintong-campus-3d/)

## 中文

**乐天出品 · 公开漫游：V4.4（网页第 8 版） · 最新 Blender 下载：V4.6**  
独立制作的校园地图与三维漫游，非学校官网。试着搜索「南环操场」，点选「骊霞体育场 · 南环操场」，就能对照俯视图和跑道近景，或从附近道路开始步行。

### Blender 建模说明

- **布局与尺度**：以[校方校园地图](https://www.xpu.edu.cn/xue_xiao_gai_kuang/xydt.htm)为布局依据，结合[校园实景](https://jw.xpu.edu.cn/info/1109/2051.htm)、[规划资料](https://www.xpu.edu.cn/info/1142/29211.htm)、[© OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)的地图数据及校内使用者反馈，估算道路、楼栋和场地的位置与比例。高度、门窗、台阶和绿化并非逐项实测。
- **从北门到图书馆**：镜池两侧以石铺平台和实体台阶衔接。图书馆南侧的《问极·仰》根据单张照片重建，背面和比例为推估。V4.4 调整了南环操场两端弧线，并沿车道复查绿篱、树干和灯座，减少地面重叠。
- **材质与光照**：砖墙、石板、沥青、树皮和叶片使用 [Poly Haven](https://polyhaven.com/license) 的 CC0 素材，不是校内实物扫描。近景表现石缝和粗糙度，网页使用轻量树木实例。夜景模拟暖色路灯在路面的明暗变化，不代表实测照度。北门贴图、远景地形等各有来源及使用条件，见网页「关于模型」；请保留相应署名、免责声明及 [Three.js 许可](./three-license.txt)。

### Blender 模型下载

下载可编辑工程推荐 **V4.6**。当前公开校园漫游仍使用 **V4.4（网页第 8 版）**；如需与网页一致，请下载 V4.4。打开对应的 GitHub Release，在 **Assets** 下下载名为 `XPU-Lintong-…-public.zip` 的项目附件，其中包含可编辑的 `.blend` 和署名说明。请不要选择 GitHub 自动生成的 **Source code (zip)** 或 **Source code (tar.gz)**：它们是仓库快照，不是 Blender 模型包。

| 版本 | 这一版的内容 |
| --- | --- |
| [V4.6（最新，推荐）](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.6) | 参照影片细化镜池反光、池岸绿篱、图书馆广场石缝和校名楼立面。 |
| [V4.5](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.5) | 细化图书馆幕墙与雨棚、北门步道与庭灯，以及两座体育场的球网和看台。 |
| [V4.4（与网页一致）](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.4) | 修正南环操场跑道与车道的交叠，复查并调整多处道路旁的绿篱、树干和灯座；与当前网页模型对应。 |
| [V4.3](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.3) | 串联中轴水景两侧的步道与台阶，完善丝霞环道及排球、乒乓球和篮球场；尚未进行 V4.4 的南环操场修正。 |
| [V4.2](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.2) | 去除示意车，增加暖光夜景，细化道路材质与植被；中轴仍采用旧布局。 |
| [V4.1](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.1) | 修订图书馆南侧雕塑《问极·仰》。 |
| [V4.0](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.0) | 加入实体台阶和花岗岩细节，重建综合食堂并加入两处快递驿站；仍采用旧版中轴布置。 |
| [V3.0](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v3.0) | 加入扫描材质、细化主要建筑立面，并制作远景地形。 |
| [V2.0](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v2.0) | 北门、图书馆和中轴的早期体块，使用程序化材质，不含图像贴图。 |

V2.0、V3.0、V4.0、V4.1 是为公开发布整理的历史版本副本，移除了当时的示意车辆。

### 网页体系与操作

1. **校园导航**：首次打开是夏日俯视图，放大显示楼名，点选后推近并显示地点卡。选起终点后再点「开始导航」，蓝线才会出现；黄色是车道标线。路线沿模型中的道路和广场铺装，止于地点附近。
2. **三维漫游与第一人称**：旋转、平移或缩放模型；选择「步行探索」从七星大道出发，也可从楼外开始。用 `WASD`、方向键或手机屏幕按钮移动，拖动环顾，按 `Esc` 退出。步行只限室外。三维模式提供日间四季和独立的夏季夜景；渲染图集展示固定机位。
3. **适用范围**：距离和时间为估算，不提供 GPS、实时通行状态或无障碍路线。门禁和场地开放情况以现场为准。

### 静态资源与加载

`main` 分支根目录主要存放网站运行文件，无需后端或构建步骤。可编辑 Blender 模型在 [GitHub Releases](https://github.com/huangqianyi2517/lintong-campus-3d/releases)，不在网页资源中。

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

**Produced by Letian (乐天出品) · Public tour: V4.4 (web release 8) · Latest Blender download: V4.6**  
This independent map and 3D tour is not an official university website. To see the latest track layout, search for `南环操场` and select `骊霞体育场 · 南环操场`. Compare the overhead map with the close-up rendering, or start a walk on the road beside the track.

### Modeling the campus in Blender

- **Layout and scale.** The [university campus map](https://www.xpu.edu.cn/xue_xiao_gai_kuang/xydt.htm) provided the layout. [Campus photographs](https://jw.xpu.edu.cn/info/1109/2051.htm), [planning documents](https://www.xpu.edu.cn/info/1142/29211.htm), map data from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright), and feedback from people on campus helped establish the relative positions and proportions of roads, buildings and grounds. Building heights, doors, windows, steps and planting are approximations rather than survey data.
- **From the north gate to the library.** Stone terraces and modeled flights of steps run along both sides of the reflecting pools. The sculpture *问极·仰*, south of the library, was reconstructed from one photograph. Its proportions and rear view are inferred. V4.4 reshaped the bends at both ends of the southern track and checked roadside hedges, tree trunks and lamp bases for overlaps with the pavement.
- **Materials and lighting.** Brick, paving, asphalt, bark and foliage use CC0 assets from [Poly Haven](https://polyhaven.com/license), not scans taken on campus. Close views show joints and variations in roughness. The web scene reuses lightweight tree instances. Pools of warm streetlight are simulated, not measured. The north gate textures and distant terrain have separate credits and terms in the site's About panel (`关于模型`). Retain the relevant credits, disclaimers and [Three.js license](./three-license.txt).

### Download the Blender models

For the editable model, start with **V4.6**. The live campus tour still uses **V4.4 (web release 8)**. Download V4.4 if you need to match the website. Open the corresponding GitHub release and download the `XPU-Lintong-…-public.zip` attachment under **Assets**. It contains an editable `.blend` file and attribution notes. Do not select GitHub’s automatically generated **Source code (zip)** or **Source code (tar.gz)**: these are repository snapshots, not Blender model packages.

| Version | What's in this version |
| --- | --- |
| [V4.6 (latest, recommended)](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.6) | Refines pool reflections, clipped hedges, library paving joints and the named teaching block’s façade using footage as reference. |
| [V4.5](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.5) | Refines the library curtain wall and canopy, north-gate paving and lamps, and the goals and stands at both athletics grounds. |
| [V4.4 (matches the website)](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.4) | Separates the southern running track from the roads and fixes several roadside overlaps involving hedges, tree trunks and lamp bases. Matches the current web model. |
| [V4.3](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.3) | Connects the paths and stairs along both sides of the central reflecting pools and refines the Sixia Loop and the volleyball, table tennis and basketball courts. Predates the V4.4 southern track correction. |
| [V4.2](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.2) | Removes placeholder vehicles, adds a warm-lit night view and refines road and vegetation materials. Retains the earlier central-axis layout. |
| [V4.1](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.1) | Refines the sculpture *问极·仰* south of the library. |
| [V4.0](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v4.0) | Models the stairs as geometry, adds granite detailing, rebuilds the dining complex and adds two parcel stations. Retains the earlier central-axis layout. |
| [V3.0](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v3.0) | Adds scanned surface textures, more detailed façades on major buildings and distant terrain. |
| [V2.0](https://github.com/huangqianyi2517/lintong-campus-3d/releases/tag/blender-v2.0) | Early geometry for the north gate, library and central axis, with procedural materials and no image textures. |

V2.0, V3.0, V4.0 and V4.1 are revised copies of historical builds prepared for public release, with the old placeholder vehicles removed.

### Web interface and controls

1. **Campus map.** The tour opens on a summer daytime map. Zoom in to reveal building names, then select a location to move closer and open its card. Choose a start and destination and press `开始导航` to draw a blue route. Yellow lines are road markings. Routes follow modeled roads and paved plazas and end near the destination.
2. **3D and first-person views.** Orbit, pan and zoom, or choose `步行探索` to start on Qixing Avenue. You can also start outside a selected building. Move with `WASD`, the arrow keys or the on-screen mobile controls. Drag to look around and press `Esc` to exit. Walking is outdoors only. The 3D views offer four daytime seasons and a separate summer night scene. The gallery shows fixed-camera renders.
3. **Limitations.** Distances and walking times are estimates. The map does not provide GPS positioning, live access information or accessible routing. Follow signs on site for gate and facility access.

### Static files and loading sequence

The root of `main` primarily contains the files needed to run the website, with no backend or build step. Editable Blender models are available in [GitHub Releases](https://github.com/huangqianyi2517/lintong-campus-3d/releases), separate from the web assets.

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
