# dsh-plot-digitizer（论文曲线图取数）

[English](README.md) | **简体中文**

**DeepSeek Harness（DSH）的实验性本地曲线图取数插件。** 在单面板二维论文图上点选三个坐标轴标定点，提取一条彩色曲线或标记点，手动修正后导出带来源信息的 CSV。

![Plot digitizer 工作台](examples/workbench-screenshot.png)

> **实验版 / Beta 提示。** 当前 v0.1 只有合成基准，**尚未完成真实论文图的独立真值验证**。请不要把提取结果直接当作“论文级准确数据”使用；务必核对叠加预览，必要时手动修正数据点。独立子代理已通过本插件的实用性与需求度分析（7/10，仅针对 utility/demand），并明确记录了这一限制。完成至少 20 个真实论文图的真值验证后，才考虑发布 v1.0 或更强的准确度声明。

## 作用是什么

阅读论文时，很多结果只以曲线图或散点图出现，没有对应的数据表。这个插件解决的就是“**把图里的数取出来**”这件事：

- 从**单面板二维笛卡尔图**中提取**一条**彩色曲线或标记点。
- 支持 **PNG / JPEG** 图片，支持 **线性轴** 或 **log10 对数轴**。
- 在本地浏览器工作台里点选 **原点、x 轴点、y 轴点** 完成坐标标定，不需要手算像素到数据的公式。
- 提供 **叠加预览**、**置信度**、**逐点像素离散度** 和 **数据空间不确定度**，方便判断哪些点需要复核。
- 可以 **拖动、添加、删除、撤销** 数据点，再把修正后的结果导出为 **CSV** 和带完整来源信息的 **JSON**。
- 所有像素计算都在本地完成：**不联网、不调用模型、不上传图片、不收集遥测**。

### 适合谁

- 需要从论文图中读取数值做 **元分析、基线对比、系统综述、实验报告或复现实验** 的研究生和科研人员。
- 希望把取数过程留在 DSH 会话里、能由 agent 触发并保留可复现记录的用户。

### 和 WebPlotDigitizer 的关系

WebPlotDigitizer、Engauge 等专用工具仍然是更完整的选择。本插件的差异点是 **agent 原生、可脚本化、本地优先、带来源记录**：同一次提取可以通过 DSH 工具调用完成，并保存图片 SHA-256、标定参数、ROI、颜色、容差和逐点不确定度。它不是 WebPlotDigitizer 的替代品，也不声称能处理所有类型的图。

## 怎么使用

### 方式一：在 DSH 里打开本地工作台（推荐）

1. 在 DSH 会话中让 agent 运行 `plot_workbench`。它会在当前工作区写出 `plot-digitizer-workbench.html`。
2. 用浏览器打开这个 HTML 文件（页面自包含，不加载任何外部资源）。
3. 点击 **选择文件** 加载一张 PNG 或 JPEG 论文图。
4. 依次点击 **Pick origin**、**Pick x-axis point**、**Pick y-axis point**，在图上点选三个像素位置，并在右侧输入对应的数据值；每个轴可以选择 `linear` 或 `log10`。
5. 在 **Series color** 里取色（也可以点 **Pick from image** 或使用下方色块），设置颜色容差；如果图例、坐标轴标签会干扰提取，用 **Draw ROI** 框出真正的绘图区。
6. 点击 **Extract series**。查看叠加预览、警告、置信度和逐点不确定度。
7. 需要修正时：
   - 用 **Edit points** 拖动某个点；
   - 用 **Add point** 在图上补点；
   - 点击表格行选中后按 Delete 或 **Delete selected** 删除；
   - 用 **Undo** 撤销。
8. 点击 **Export CSV** 或 **Export JSON** 导出修正后的结果。

### 方式二：让 agent 直接调用工具

先让 agent 调用 `plot_inspect` 查看图片尺寸、主色、背景和可能的坐标轴候选；再调用 `plot_extract`：

```json
{
  "image": "figures/fig3.png",
  "color": "#d62728",
  "calibration": {
    "origin": [80, 520],
    "xPoint": [720, 520],
    "yPoint": [80, 80],
    "xOrigin": 0,
    "xValue": 10,
    "yOrigin": 0,
    "yValue": 100,
    "xScale": "linear",
    "yScale": "linear"
  },
  "roi": { "x": 80, "y": 80, "width": 641, "height": 441 },
  "tolerance": 45,
  "mode": "auto"
}
```

参数说明：

- `origin`：数据原点，通常是坐标轴左下角。
- `xPoint` / `yPoint`：x 轴、y 轴上任意两个已知像素位置。
- `xValue` / `yValue`：上述点对应的数据值；`xOrigin` / `yOrigin` 是原点处的数据值。
- 对数轴：把 `xScale` 或 `yScale` 设为 `"log"`，并保证原点和点值都为正数（例如 `yOrigin: 0.1, yValue: 1000`）。
- `roi`：可选，像素矩形，用来排除图例、标题和坐标轴标签。
- `mode`：`auto`（默认，根据连通域自动判断）、`line`（逐列取匹配像素的加权中心）、`markers`（连通域中心）。
- `tolerance`：RGB 欧氏颜色容差，默认 45；JPEG 或抗锯齿线可以适当调大，但过大会混入其他曲线。

### 方式三：从插件市场或命令行安装

在 DSH 的插件市场里安装 **Plot digitizer (experimental)** / **论文曲线图取数（实验版）** 条目。也可以从 CLI 管理的 profile 安装预构建 tarball：

```sh
dsh plugin --profile web add https://github.com/loglixiaobu/dsh-plot-digitizer/releases/download/v0.1.0/dsh-plot-digitizer-0.1.0.tgz
```

本地开发目录可以通过 **Plugins → Add plugin** 添加。Desktop 版由应用自己管理 profile，请优先使用 **Plugins** 页面而不是 CLI 的 profile 命令。

## 工具与输出

| 工具 | 作用 |
| --- | --- |
| `plot_inspect` | 只读检查图片：尺寸、SHA-256、主色、估计背景、可能是坐标轴的长横线/竖线，以及建议的绘图区。不会自动猜标定参数。 |
| `plot_extract` | 确定性提取一条彩色曲线或标记点，写出 `<stem>-series.csv`、`<stem>-series.json`、`<stem>-overlay.svg`，默认放在 `plot-digitizer-output`。 |
| `plot_workbench` | 写出自包含的本地 HTML 工作台，用于点选标定、预览、修正点和导出。 |

### 输出文件

- **CSV**：`x, y, pixel_x, pixel_y, spread_px, uncertainty_x, uncertainty_y, confidence, component_pixels`
- **JSON 来源记录**：图片 SHA-256、尺寸、格式、标定参数、ROI、颜色、容差、算法版本、统计信息、警告和逐点数据。
- **叠加 SVG**：原图 + 标定轴 + ROI + 提取点，用于人工核对。

### 置信度与不确定度

每个点都有 `confidence`（`high` / `medium` / `low` / `manual`）、`spreadPx`、`uncertaintyX`、`uncertaintyY` 和 `componentPixels`。折线点至少匹配 2 个像素且加权纵向离散度不超过 2.5 px 时为 `high`；标记点至少 8 px、形状较紧凑且不狭长时为 `high`。低置信度点会在 `warnings` 里提示；使用数值前请先看叠加预览。

## 作用范围与已知限制

**v0.1 支持：** 单面板二维笛卡尔图；PNG / JPEG；线性或 log10 轴；每次提取一条纯色曲线或一组标记点；手动标定和 ROI；工作台手动修正。

**不在范围内：** 多面板图、三维图、极坐标/三元图、热力图和渐变、堆叠或重叠曲线、只有误差棒的系列、自动坐标轴识别、自动移除图例。JPEG 压缩会改变边缘颜色；抗锯齿或很粗的线会让中心偏移；阶跃跳变处会出现较大的单点误差。这些情况请放大图片、缩窄 ROI 或手动修正，并始终核对叠加预览。

**准确度证据：** 仓库包含 24 个带精确真值的合成基准（见 [docs/BENCHMARK.md](docs/BENCHMARK.md)）。当前结果：中位 MAE 为 y 轴范围的 **0.0318%**，平均 **0.0337%**，最差单图 MAE **0.1087%**，失败率 **0%**（失败指 MAE > 2% 或没有提取到点）。最差单点误差出现在阶跃跳变处。**真实论文图的独立真值验证尚未完成**；请把结果当作 v0.1 证据并人工核对。需求分析见 [docs/DEMAND.md](docs/DEMAND.md)。

## 隐私与安全

- 插件本身不发起网络请求、不调用模型、不发送遥测。
- 只读取你传入的图片路径；只写入指定的输出目录（默认 `<workspace>/plot-digitizer-output`）。
- 工作台完全在浏览器标签页内运行，通过浏览器 File API 读取图片，导出文件在本地生成。
- 插件不会修改源图片。

## 开发

```sh
npm install
npm run build       # 打包 lib/index.js 并内嵌工作台 HTML
npm test            # 12 个单元/集成测试
npm run benchmark   # 重新生成 docs/BENCHMARK.md 和 docs/benchmark-results.json
npm run ui-test     # 用 Playwright + Edge 跑浏览器工作台测试
npm pack            # 生成 dsh-plot-digitizer-0.1.0.tgz
```

源码结构：

- `src/calibrate.js`：仿射像素/数据标定，支持线性和 log10。
- `src/image.js`：PNG/JPEG 解码和合成测试图绘制。
- `src/color.js`：颜色解析、主色提取、背景估计。
- `src/extract.js`：掩码、折线/标记点提取、置信度、CSV/JSON/SVG 构建。
- `src/index.js`：DSH Host 工具 `plot_inspect`、`plot_extract`、`plot_workbench`。
- `src/workbench-client.js` + `src/workbench-template.html`：本地浏览器工作台。
- `scripts/benchmark.mjs`：可复现的合成准确度基准。

## 许可

MIT © 2026 loglixiaobu。见 [LICENSE](LICENSE)。
