# 科研项目研究计划甘特图

> 单文件 **双语** HTML 模板，为科研项目申报书 / 开题报告 / 中期检查 / 结题验收的 **PPT 嵌入图** 提供 16:9 与 2.45:1 两种版式。**所见即所得 → 直接打印 PDF → 拖入 PPT**。零依赖、零构建、零 CDN。**内置 EN/中 切换按钮。**

本仓库以 [CC BY-NC 4.0](./LICENSE) 授权 — 允许个人使用并署名，**禁止商业使用**。

> 英文版本见 [README.md](./README.md)。

---

## 预览

中文（默认）— 上排；英文（`?#lang=en`）— 下排。

| 标准版 16:9 (13.33×7.5in) | 宽幅版 2.45:1 (18.38×7.5in) |
|:---:|:---:|
| ![standard](./screenshots/standard.png) | ![wide](./screenshots/wide.png) |
| **English** — 点一下 `中 / EN` 按钮就会变成下面的样子 | |
| ![en-standard](./screenshots/en-standard.png) | ![en-wide](./screenshots/en-wide.png) |

> 全部 4 张预览图均为 `gantt.html` 默认占位数据 **实际渲染** 截取（Chrome headless 打印 → 转 PNG），与浏览器中打开文件所见一致。

---

## 为什么存在

大多数学术模板甘特图迫使你在以下三者之间二选一：

1. **重量级工具** — MS Project / Smartsheet — 需要账号、手动调整，最终导出像 Excel 截图
2. **CSS 框架生成器** — 引入 200KB Tailwind / D3 + 构建步骤，配色难改
3. **手写 SVG** — 美观但每次改动都是改代码

本模板是**第四种选择**——一个 HTML 文件、约 150 行布局 CSS、几行 Frappe 风格的箭头路由、一个可编辑数据块。打开、编辑 5 个变量、点 `中 / EN`（如果需要英文版）、Ctrl/Cmd+P、拖 PDF 入 PPT。

---

## 特性

- **双语 — 内置** — 中文（默认）和英文。**右上角 `中 / EN` 按钮一键切换**，无需刷新页面。URL hash 持久化（`#lang=en`）
- **零依赖** — 单文件 `gantt.html`，无 npm / CDN / 字体下载
- **两版式共存** — 标准 16:9（PPT 整页用）/ 宽幅 2.45:1（PPT 上下还有内容用），通过工具栏或 URL hash (`#standard` / `#wide`) 切换
- **打印 PDF 就绪** — 工具栏在 `@media print` 下自动隐藏，PDF 单页尺寸与所选版式一致
- **Frappe 风格智能依赖箭头** — 三种路由（同行直连 / 跨行 L 型 / 紧邻 U 型）自动选择，箭头永远不穿越其他任务条
- **1-4 年度四级结构** — 每年度一条汇总带，严格 4 任务（最佳：12-20 个任务）
- **跨年任务支持** — Y1 任务的结束日落在 Y2 内也能正确绘制
- **中英混排** — 宋体衬线正文 + Times New Roman 数字英文标题；macOS / Windows / Linux 渲染一致
- **打印输出保真** — 装饰阴影/模糊/动画仅在 screen 触发，与语言状态无关，PDF 字节级一致

---

## 快速开始

### 1. 浏览器预览

```bash
# macOS
open gantt.html
# Linux
xdg-open gantt.html
# Windows
start gantt.html
```

打开后右上角显示**浮动工具栏**，含三个按钮：

- `标准 16:9` / `Standard 16:9` — 主要幻灯片版式
- `宽幅 2.45:1` / `Wide 2.45:1` — 上下还有内容的宽幅版
- `中 / EN` — 语言切换（当前语言加粗）

PDF 导出时整个工具栏自动隐藏。

### 2. 编辑数据

打开 `gantt.html`，**只编辑顶部 `// 0) I18N` 和 `// 1) 实例数据` 区段**：

| 变量 | 含义 |
|------|------|
| `START` | 项目开始日期（`new Date(年, 月-1, 日)`） |
| `TOTAL_DAYS` | 总天数（36 个月 → 1095；48 个月 → 1461；60 个月 → 1826） |
| `PROJECT.*` | 中文版项目元数据（副标题/期间/月份数） |
| `PROJECT_EN.*` | 英文版项目元数据覆盖值 |
| `DATA["zh-CN"]` | 中文任务列表（4 年 × 4 任务） |
| `DATA["en"]` | 同样的任务 ID 和日期，英文名/标题 — **两份必须同步编辑** |
| `DEPS` | 任务依赖 `[[from, to], ...]`（语言无关） |

> ⚠️ 渲染逻辑在 `// 2)-5)` 区段，**非必要请勿修改**。

### 3. 切换语言（可选）

- 点工具栏的 `中 / EN` 按钮，**或**
- URL 末尾追加 `#lang=en`（或 `#lang=zh-CN`），**或**
- 直接分享深链：`file:///…/gantt.html#lang=en&wide` 打开就是英文+宽幅

### 4. 导出 PDF

**方法 A：浏览器菜单**

1. 在工具栏选好版式 + 语言
2. `Ctrl/Cmd + P` → "另存为 PDF"
3. 边距选 **"无"**（关键）
4. 取消勾选 **"页眉和页脚"**（关键）
5. 拖入 PPT 即可

**方法 B：命令行（批量/脚本）**

```bash
# 中文（默认）— 标准 16:9
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=output_zh_standard.pdf \
  file://"$(pwd)/gantt.html"

# 英文 宽幅 2.45:1
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=output_en_wide.pdf \
  file://"$(pwd)/gantt.html#lang=en&wide"
```

URL hash 组合速查：

| Hash | 效果 |
|------|------|
| （无） | 中文，标准 16:9 |
| `#wide` | 中文，宽幅 2.45:1 |
| `#lang=en` | 英文，标准 16:9 |
| `#lang=en&wide` | 英文，宽幅 2.45:1 |

---

## 数据格式

### `DATA["zh-CN"]` 每项

```js
{ yr:1, summary:"搭建平台、构建原型、夯实基础", color:"y1", tasks:[
  {id:"1.1", name:"项目启动与总体方案细化", s:"YYYY-MM-DD", e:"YYYY-MM-DD"},
]}
```

### `DATA["en"]` 每项 — 同样结构，英文内容

```js
{ yr:1, summary:"Foundation, prototyping, baseline", color:"y1", tasks:[
  {id:"1.1", name:"Project kickoff and master plan", s:"YYYY-MM-DD", e:"YYYY-MM-DD"},
]}
```

| 字段 | 必填 | 说明 |
|------|------|------|
| `yr` | 是 | 1-4 |
| `summary` | 是 | 年度总括，**单行 ≤ 40 字符** 渲染最佳（多行会被截断） |
| `color` | 是 | `y1` / `y2` / `y3` / `y4` |
| `tasks[].id` | 是 | 用于 `DEPS` 引用；中英两个 DATA 共用同一套 ID |
| `tasks[].s/e` | 是 | ISO 日期，允许跨年 |

### `DEPS` 每项

```js
["1.1","1.2"]   // 1.1 完成 → 启动 1.2
```

引用的 `id` 必须同时存在于 `DATA["zh-CN"]` 和 `DATA["en"]`。

### 调色板

| 年度 | 颜色 | HEX |
|---|---|---|
| Y1 | 蓝 | `#2e6f9e` |
| Y2 | 绿 | `#2e7d4f` |
| Y3 | 橙 | `#b85a1e` |
| Y4 | 紫 | `#6e3f8a` |

需要换色，改 `:root { --y1: ... }`（CSS 顶部）即可，所有 bar / year-tag / year-band 自动同步。

---

## 依赖箭头算法

参考 [Frappe Gantt](https://github.com/frappe/gantt)，每对依赖 `(from, to)` 自动选择：

| 情形 | 路由 |
|------|------|
| 同行 | 水平直线 |
| 跨行 + `to` 起点在 `from` 终点右侧 (>8px) | L 路由（直下 → 直右） |
| 跨行 + `to` 起点紧邻 `from` 终点 (≤8px) | U 路由（左绕 12px 后下） |

调整常量（在 `render()` 顶部）：

```js
const PADDING = 8;   // 同行容差（像素）
const CURVE   = 5;   // 圆角半径
const DETOUR  = 12;  // U 路由左绕距离
```

U 路由**被源 bar 左边缘绑定**，永远不会越过其他 bar。

---

## 架构

HTML 文件由 `═══` 注释切为 6 段：

| 段 | 行数 | 作用 | 是否可改 |
|---|------|------|---------|
| `0) I18N` | ~60 | 双语词典 + applyLang + toggleLang | ✅ 仅扩展 UI 文案 |
| `1) 实例数据 · 编辑此段` | ~80 | START / PROJECT / PROJECT_EN / DATA["zh-CN"] / DATA["en"] / DEPS | ✅ 是 |
| `2) HEADER / FOOTER` | ~10 | 把当前项目元数据写入 DOM | ❌ |
| `3) RENDER` | ~20 | 构建左栏任务列表（语言切换时自动 re-render） | ❌ |
| `4) BARS + ARROWS` | ~110 | SVG 箭头 + bar 几何 | ❌ |
| `5) MODE + LANGUAGE SWITCHER` | ~50 | 版式 + i18n + URL hash 同步 | ❌ |

CSS 用 `:root` 自定义属性统一调色，重命名一处即可全图生效。所有装饰（阴影/模糊/hover lift）都在 `@media screen` 内并在 `@media print` 下被剥除，PDF 输出与静态无装饰版字节级一致。

---

## 项目结构

```
academic-gantt/
├── LICENSE                  # CC BY-NC 4.0 全文
├── README.md                # 英文文档
├── README.zh-CN.md          # 本文件（中文）
├── .gitignore               # OS / IDE / PDF 输出忽略
├── gantt.html               # 唯一源文件（模板 + 双语实例）
└── screenshots/
    ├── standard.png         # 16:9 预览（中文，默认）
    ├── wide.png             # 2.45:1 预览（中文，默认）
    ├── en-standard.png      # 16:9 预览（英文）
    └── en-wide.png          # 2.45:1 预览（英文）
```

---

## 本地开发

无构建步骤。迭代时：

1. 编辑 `gantt.html`
2. 浏览器刷新（Cmd/Ctrl+R）
3. 切换版式 + 语言验证两个版本
4. 点工具栏按钮验证 URL hash 更新

为防止双语版式回归，可一键重渲染全部 4 张图：

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
for cfg in "zh-standard:" "zh-wide:wide" "en-standard:lang=en" "en-wide:lang=en&wide"; do
  name="${cfg%%:*}"; hash="${cfg##*:}"
  "$CHROME" --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
    --print-to-pdf=/tmp/_${name}.pdf "file://$(pwd)/gantt.html#$hash"
  sips -s format png /tmp/_${name}.pdf --out "screenshots/${name}.png" > /dev/null
  rm /tmp/_${name}.pdf
done
```

（Linux / Windows 替换 Chrome 路径，用 `pdftoppm -png` 或 `gswin64c` 替代 `sips`。）

---

## 许可

本项目以 [CC BY-NC 4.0](./LICENSE) 授权。

- ✅ 个人使用、修改、再分发
- ✅ 使用时**必须注明原作者与出处**
- ❌ **禁止商业使用** — 如需商业使用，请联系作者另行授权

---

## 致谢

- 智能箭头路由：[Frappe Gantt](https://github.com/frappe/gantt)
- 配色思路：[Datawrapper](https://www.datawrapper.de/) 学术配色指南
- 字体：系统宋体栈 (macOS / Windows / Linux 通用)
