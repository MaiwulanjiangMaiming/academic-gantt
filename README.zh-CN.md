# 科研项目研究计划甘特图

> 单文件 HTML 模板，为科研项目申报书 / 开题报告 / 中期检查 / 结题验收的 **PPT 嵌入图** 提供 16:9 与 2.45:1 两种版式，**所见即所得 → 直接打印 PDF → 拖入 PPT**。零依赖、零构建、零 CDN。

本仓库以 [CC BY-NC 4.0](./LICENSE) 授权 — 允许个人使用并署名，**禁止商业使用**。

> 英文版本见 [README.md](./README.md)。

---

## 预览

| 标准版 16:9 (13.33×7.5in) | 宽幅版 2.45:1 (18.38×7.5in) |
|:---:|:---:|
| ![standard](./screenshots/standard.png) | ![wide](./screenshots/wide.png) |
| 适用：PPT 整页就是甘特图 | 适用：PPT 上下还有标题/页脚/注解 |

> 预览图均为 `gantt.html` 默认占位数据 **实际渲染** 截取（Chrome headless 打印 → 转 PNG），与浏览器中打开文件所见一致。

---

## 为什么存在

大多数学术模板甘特图迫使你在以下三者之间二选一：

1. **重量级工具** — MS Project / Smartsheet — 需要账号、手动调整，最终导出像 Excel 截图
2. **CSS 框架生成器** — 引入 200KB Tailwind / D3 + 构建步骤，配色难改
3. **手写 SVG** — 美观但每次改动都是改代码

本模板是**第四种选择**——一个 HTML 文件、约 150 行布局 CSS、几行 Frappe 风格的箭头路由、加一个可编辑数据块。

---

## 特性

- **零依赖** — 单文件 `gantt.html`，无 npm / CDN / 字体下载
- **两版式共存** — 标准 16:9（PPT 整页用）/ 宽幅 2.45:1（PPT 上下还有内容用），通过顶部按钮或 URL hash (`#standard` / `#wide`) 切换
- **打印 PDF 就绪** — 顶部切换按钮在 `@media print` 下自动隐藏，PDF 单页尺寸与所选版式一致
- **Frappe 风格智能依赖箭头** — 三种路由（同行直连 / 跨行 L 型 / 紧邻 U 型）自动选择，箭头永远不穿越其他任务条
- **1-4 年度四级结构** — 每年度一条汇总带，严格 4 任务（最佳：12-20 个任务）
- **跨年任务支持** — Y1 任务的结束日落在 Y2 内也能正确绘制
- **中英混排** — 宋体衬线正文 + Times New Roman 数字英文标题；macOS / Windows / Linux 渲染一致
- **打印输出保真** — 装饰阴影/模糊/动画仅在 screen 触发，PDF 字节级一致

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

打开后右上角显示**版式切换面板**，含占位数据。

### 2. 编辑数据

打开 `gantt.html`，**只编辑顶部 `// 1) 实例数据 · EDIT THIS SECTION` 区段**：

| 变量 | 含义 |
|------|------|
| `START` | 项目开始日期（`new Date(年, 月-1, 日)`） |
| `TOTAL_DAYS` | 总天数（36 个月 → 1095；48 个月 → 1461；60 个月 → 1826） |
| `PROJECT.*` | 顶部标题/副标题/研究周期/月份数 |
| `DATA` | 任务列表（4 年 × 4 任务） |
| `DEPS` | 任务依赖 `[[from, to], ...]` |

> ⚠️ 渲染逻辑在 `// 2)-5)` 区段，**非必要请勿修改**。

### 3. 导出 PDF

**方法 A：浏览器菜单**

1. 在 `gantt.html` 中点击右上角切换到你需要的版式
2. `Ctrl/Cmd + P` → "另存为 PDF"
3. 边距选 **"无"**（关键）
4. 取消勾选 **"页眉和页脚"**（关键）
5. 拖入 PPT 即可

**方法 B：命令行（批量/脚本）**

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=output_standard.pdf \
  file://"$(pwd)/gantt.html#standard"
```

---

## 数据格式

### `DATA` 每项

```js
{ yr:1, summary:"搭建平台、构建原型、夯实基础", color:"y1", tasks:[
  {id:"1.1", name:"任务 1.1 名称", s:"YYYY-MM-DD", e:"YYYY-MM-DD"},
]}
```

| 字段 | 必填 | 说明 |
|------|------|------|
| `yr` | 是 | 1-4 |
| `summary` | 是 | 年度总括，4-16 字最佳 |
| `color` | 是 | `y1` / `y2` / `y3` / `y4` |
| `tasks[].id` | 是 | 用于 `DEPS` 引用 |
| `tasks[].s/e` | 是 | ISO 日期，允许跨年 |

### `DEPS` 每项

```js
["1.1","1.2"]   // 1.1 完成 → 启动 1.2
```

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

HTML 文件由 `═══` 注释切为 5 段：

| 段 | 行数 | 作用 | 是否可改 |
|---|------|------|---------|
| `1) 实例数据 · 编辑此段` | ~50 | `START / PROJECT / DATA / DEPS` | ✅ |
| `2) HEADER / FOOTER` | ~10 | 把 PROJECT 写入 DOM | ❌ |
| `3) RENDER` | ~20 | 构建左栏任务列表 | ❌ |
| `4) BARS + ARROWS` | ~110 | SVG 箭头 + bar 几何 | ❌ |
| `5) MODE SWITCHER` | ~25 | 版式切换 + URL hash 处理 | ❌ |

CSS 用 `:root` 自定义属性统一调色，重命名一处即可全图生效。

---

## 项目结构

```
academic-gantt/
├── LICENSE                  # CC BY-NC 4.0 全文
├── README.md                # 英文文档
├── README.zh-CN.md          # 本文件（中文）
├── .gitignore               # OS / IDE / PDF 输出忽略
├── gantt.html               # 唯一源文件（模板 + 实例）
└── screenshots/
    ├── standard.png         # 16:9 预览
    └── wide.png             # 2.45:1 预览
```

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
