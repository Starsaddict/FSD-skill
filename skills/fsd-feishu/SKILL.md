---
name: fsd-feishu
description: "将本地 Markdown FSD 与 SVG/PNG 图表统一排版并发布到飞书云文档（Feishu Docx / Wiki）的专用适配 Skill。核心负责两件事：（1）文档在飞书中统一格式——正文自动编号标题（seq=auto 去手写前缀）、Contents 目录表 XML 排版、Open Check 评论与汇总表、发布前清理修订残留；（2）本地 SVG 转高清 PNG（或直接用 Sketch 导出 PNG）上传飞书，替换 Placeholder 或插入本地 Markdown 已上传的文档（默认推荐路径），同时可选支持飞书原生画板写入与局部节点编辑。当需要将写好的 FSD 导入飞书、统一或只读核验飞书 FSD 格式、把本地 SVG 渲染成 PNG 上传飞书，或编辑飞书原生画板时使用。"
---

# fsd-feishu（飞书 FSD 格式统一与图资产发布）

承接 `fsd-writer`（Markdown 正文）与 `fsd-diagram` / `fsd-sketch`（本地 SVG / PNG），负责**飞书云文档落地**的全套平台专属规则，避免飞书细节反向侵入日常写作与本地作图。

---

## 何时使用

- 将本地 Markdown FSD 导入或同步到飞书云文档（Docx / Wiki），并按团队标准统一飞书排版
- 将本地 `fsd-diagram` 产出的 SVG 渲染为高清 PNG（或直接使用 `fsd-sketch` PNG），上传到飞书文档并替换 `[VISUAL-PLACEHOLDER]` 或插入对应位置
- 对已有飞书 FSD 做格式纠偏（修复手写标题号、目录表字面量 `<br/>`、删除线残留等）
- 对已有飞书 FSD 做**只读格式核验**（自动编号、`Contents` 目录表、评论锚点），如 `fsd-writer` QA 的对象是飞书文档时
- （可选）用户明确要求使用可在线编辑的**飞书原生画板**而非 PNG 图片时，写入或局部修改画板

---

## Reference 按需读取索引

**仅在进入对应任务阶段时读取相应参考文件：**

| 触发场景 | 必读 Reference |
|---|---|
| 统一飞书文档格式（正文自动编号 `seq="auto"`、目录表 XML 排版、Open Check 评论与汇总表、发布前清理与回读核验） | [`references/feishu-doc-formatting.md`](references/feishu-doc-formatting.md) |
| 将本地 SVG 渲染为高清 PNG（字库/倍图/目视核验）并上传到飞书文档替换 Placeholder | [`references/svg-to-png-upload.md`](references/svg-to-png-upload.md) |
| （可选）用户明确要求写入或局部修改**飞书原生画板**（原生带箭头连接线、DSL 圆柱数据源与点线数据流） | [`references/feishu-whiteboard.md`](references/feishu-whiteboard.md) |
| （可选）对**已有飞书原生画板**做备份、局部增删、几何保真重建或碎片文本合并 | [`references/board-roundtrip.md`](references/board-roundtrip.md) |
| 用户主动要求评估 Skill 缺陷或起草脱敏改进反馈（日常使用完全静默，不主动打扰） | [`references/skill-feedback.md`](references/skill-feedback.md) |

---

## 核心工作流

### 路径 A：飞书文档格式统一（Markdown → 飞书 / 精修飞书文档）

1. 读取 `references/feishu-doc-formatting.md`，先判定场景：
   - **新建导入**：飞书中尚无该文档，按规范映射后整篇写入。
   - **已有文档增量编辑**：**全程禁止 `overwrite` 整篇**——先 fetch 最新 block ID，按块修改；保留图片、画板与评论锚点；写后回读受影响范围。
   - **只读核验**：仅检查自动编号、目录表与评论锚点，不写入，输出问题清单（可并入 `fsd-writer` QA 报告）。
2. 逐项落地飞书格式规范（不改动任何业务口径）：
   - **正文自动编号**：Markdown 带章节号的标题映射为 `<h1/h2/h3 seq="auto">标题名</h1/h2/h3>`，去掉手写 `1` / `1.1` 前缀；无编号小标题不加 `seq="auto"`。
   - **目录表 XML 排版**：左列普通段落写 `1. Background`（带句点，不用列表）；右列每项独立 `<p>`，次级加粗顶格，再次级不加粗且段首两个全角空格（U+3000），严禁残留字面量 `<br/>`。
   - **Open Check 与清理**：可锚定飞书评论，文末汇总表必留；清除删除线与批注式修订残留。
3. 写入飞书后**必须回读核验**（显示编号与 Markdown 一致、目录表无 `<br/>`、表格列宽与图片完整）。

### 路径 B：本地 SVG 转高清 PNG 并上传飞书（推荐默认路径）

同时支持：替换飞书中的 `<callout>` 占位块，以及向本地 Markdown 已上传的文档插入 PNG（不假设存在 `<callout>`）。`fsd-sketch` PNG 跳过渲染，直接走核验与上传。

1. 读取 `references/svg-to-png-upload.md`。
2. 将本地 SVG 按 2x 高清渲染为 PNG（确认中文字体如 Noto Sans SC 正常渲染、白底无裁切、无文字溢出或遮挡），**目视检查 PNG**。
3. 用 `lark-cli`（相对路径 `@./...`）按 block ID 将 PNG 替换占位块或插入目标位置，图注只保留一处，写后回读核验。

### 路径 C：（可选）写入或局部编辑飞书原生画板

仅当用户明确要求**飞书原生画板**（而非 PNG 静态图）时执行：
- 读取 `references/feishu-whiteboard.md`（已有画板局部改图时一并读 `references/board-roundtrip.md`）。
- 严格遵守原生带箭头连接线、DSL 原生圆柱数据源与点线数据流约束；先备份 `raw` 与 `preview`，写入后导出 `raw` 与真实 `preview` 双核验。

---

## 规范改进反馈（低侵入）

- **个案静默**：仅针对当前文档的单次排版微调或上传操作，直接执行，不提 Skill 反馈。
- **轻度触发**：仅当用户**明确质疑或推翻本 Skill 飞书格式/上传/画板规范本身**（疑似不完整、不适配场景、口径有问题或过于死板），才在完成修改后的回复末尾附一句简短提示（*“注：这似乎涉及本 Skill 规范本身，如需反馈改进，可让我生成一份脱敏 Issue 草稿。”*），绝不反复追问或擅自调 `gh` 提交；用户要求起草反馈时再读取 [`references/skill-feedback.md`](references/skill-feedback.md)。
