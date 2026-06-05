# Academic Research Gantt · 科研项目研究计划甘特图

> 单文件 HTML 模板，为科研项目申报书 / 开题报告 / 中期检查 / 结题验收的 **PPT 嵌入图** 提供 16:9 与 2.45:1 两种版式，**所见即所得 → 直接打印 PDF → 拖入 PPT**。

本仓库以 [CC BY-NC 4.0](./LICENSE) 授权 — 允许个人使用并署名，**禁止商业使用**。

---

## 预览

| 标准版 16:9 (13.33×7.5in) | 宽幅版 2.45:1 (18.38×7.5in) |
|:---:|:---:|
| ![standard](./screenshots/standard.png) | ![wide](./screenshots/wide.png) |
| 适用：PPT 整页就是甘特图 | 适用：PPT 上下还有标题/页脚/注解 |

> 预览图均为 `gantt.html` 默认占位数据 **实际渲染** 截取（Chrome headless 打印 → 转 PNG），与浏览器中打开文件所见一致。

---

## 特性

- **零依赖、零构建**：一个 `gantt.html` 即全部源码；不引入任何 npm / CDN / 字体文件
- **所见即所得**：浏览器中切换版式，Ctrl/Cmd + P 直接导出 PDF，PDF 直接拖入 PPT
- **两种版式共处一文件**：标准 16:9（PPT 整页用）/ 宽幅 2.45:1（PPT 上下还有内容用）通过顶部按钮或 URL hash (`#standard` / `#wide`) 切换
- **Frappe 风格智能箭头**：自动判断"同行直连 / 跨行 L 型 / 紧邻 U 型"三种路由，不会穿越其他任务条
- **年度四级结构**：1 级年度汇总 + 2 级任务，每年严格 4 个任务（建议 12–20 个任务）
- **跨年任务支持**：Y1 任务的结束日落在 Y2 内也能正确绘制
- **中英混排**：宋体 + Times New Roman，标题双语、图例中文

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

打开后右上角有 **标准 16:9** / **宽幅 2.45:1** 切换按钮，PDF 导出时这两个按钮会自动隐藏。

### 2. 编辑数据

打开 [gantt.html](./gantt.html)，**只编辑顶部 `// 1) 实例数据 · EDIT THIS SECTION` 区段**：

| 变量 | 含义 |
|------|------|
| `START` | 项目开始日期（`new Date(年, 月-1, 日)`） |
| `TOTAL_DAYS` | 总天数（36 个月 → 1095；48 个月 → 1461；60 个月 → 1826） |
| `PROJECT.title` / `subtitle` / `period` / `months` | 顶部标题/副标题/研究周期/月份数 |
| `DATA` | 任务列表（4 年 × 4 任务） |
| `DEPS` | 任务依赖 `[[from, to], ...]` |

> ⚠️ 模板渲染逻辑在 `// 2)` 之后的区段，**非必要请勿修改**，否则可能影响布局。

### 3. 导出 PDF

**方法 A：浏览器菜单**

1. 在 `gantt.html` 中点击右上角切换到你需要的版式
2. `Ctrl/Cmd + P` → "另存为 PDF"
3. 边距选 **"无"**（关键）
4. 取消勾选 **"页眉和页脚"**（关键）
5. 拖入 PPT 即可

**方法 B：命令行（批量/脚本）**

```bash
# 标准 16:9
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --no-pdf-header-footer \
  --print-to-pdf=output_standard.pdf \
  file://"$(pwd)/gantt.html#standard"

# 宽幅 2.45:1
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --no-pdf-header-footer \
  --print-to-pdf=output_wide.pdf \
  file://"$(pwd)/gantt.html#wide"
```

---

## 数据格式详解

### `DATA` 每项

```js
{ yr:1, summary:"第1年度总括（四字 × 3 短语）", color:"y1", tasks:[
  {id:"1.1", name:"任务1.1名称", s:"YYYY-MM-DD", e:"YYYY-MM-DD"},
  {id:"1.2", name:"任务1.2名称", s:"YYYY-MM-DD", e:"YYYY-MM-DD"},
  // ...
]}
```

- `yr` — 第几年度（1–4）
- `summary` — 年度总括，4–16 字最佳
- `color` — 年度色，取值 `y1`(蓝) / `y2`(绿) / `y3`(橙) / `y4`(紫)
- `tasks[].id` — 任务编号，决定依赖关系引用
- `tasks[].s / e` — 起始 / 结束日期（`YYYY-MM-DD`），跨年允许

### `DEPS` 每项

```js
["1.1","1.2"]   // 表示 1.1 完成 → 启动 1.2
```

`from` 必须在 `to` 之前（同年内或跨年均可）；引用的 `id` 必须存在于 `DATA` 中。

### 调色板

| 年度 | 颜色 | HEX |
|---|---|---|
| Y1 | 蓝 | `#2e6f9e` |
| Y2 | 绿 | `#2e7d4f` |
| Y3 | 橙 | `#b85a1e` |
| Y4 | 紫 | `#6e3f8a` |

如需自定义颜色，编辑 `<style>` 中 `bar.y1 / y2 / y3 / y4` 与 `year-tag.y1 / y2 / y3 / y4`、`year-band span:nth-child(N)` 三个位置（必须三处同步修改）。

---

## 依赖箭头算法

参考 [Frappe Gantt](https://github.com/frappe/gantt) 的智能路由策略，对每一对依赖 `(from, to)` 自动选择以下三种之一：

| 情形 | 路由 |
|------|------|
| 同行 | 水平直线 |
| 跨行 + `to` 起点明显在 `from` 终点右侧 | L 路由（直下 → 直右） |
| 跨行 + `to` 起点与 `from` 终点紧邻（≤8px） | 小幅 U 路由（左绕 12px 后再下） |

调整 `PADDING` / `CURVE` / `DETOUR` 三个常量（在 `render()` 函数顶部）可微调密度。

---

## 项目结构

```
Gantt_Graph/
├── LICENSE                  # CC BY-NC 4.0 协议全文
├── README.md                # 本文件
├── .gitignore               # 忽略 macOS/Windows/Linux/IDE 垃圾文件
├── gantt.html               # 唯一源文件：模板 + 实例（含两版式切换）
└── screenshots/
    ├── standard.png         # 标准 16:9 预览图（gantt.html 实际渲染）
    └── wide.png             # 宽幅 2.45:1 预览图（gantt.html 实际渲染）
```

---

## 路线图

- [ ] 自动按 `s / e` 日期生成 12 个季度的真实季度标签
- [ ] `Deps` 边类型可视化（FS / SS / FF / SF）
- [ ] 导出为 SVG / PNG（不依赖 Chrome headless）
- [ ] Excel → JSON 一键转换脚本（`gen_gantt.py`）

---

## 许可

本项目以 [CC BY-NC 4.0](./LICENSE) 授权：

- ✅ 个人使用、修改、再分发
- ✅ 使用时**必须注明原作者与出处**
- ❌ **禁止商业使用**

如需商业使用，请联系作者另行授权。

---

## 致谢

- 智能箭头路由：[Frappe Gantt](https://github.com/frappe/gantt)
- 配色思路：[Datawrapper](https://www.datawrapper.de/) 学术配色指南
