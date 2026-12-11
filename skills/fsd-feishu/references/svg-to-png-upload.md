# 本地 SVG 转高清 PNG 并上传飞书文档指南

当研发或产品在本地使用 `fsd-diagram` 产出了标准 SVG 图表，并希望以**静态高清图片**形式插入飞书云文档时（相比原生画板，渲染效果 100% 保真、不受画板节点与点线/圆柱导出限制），遵循本指南。`fsd-sketch` 导出的 PNG 跳过第 1 节渲染，直接走第 2、3 节。

---

## 1. 本地 SVG 渲染为高清 PNG

### 渲染要求
- **分辨率**：至少 **2x 倍图**（或等效 192–240 DPI），保证飞书文档正文与点击放大后文字边缘锐利无锯齿。
- **画布底色**：纯白底（`#ffffff`），四周保留适当安全留白（建议 `20–32px`），避免贴边裁切。
- **字体完整性**：确认 SVG 中使用的字体在本机已安装（中英文混排优先 **Noto Sans SC** / **PingFang SC**）；若渲染器找不到中文字体会出现豆腐块或换行错位，必须先检查字体再渲染。

### 推荐渲染工具（按环境可用性择一）

1. **`resvg` / `rsvg-convert`（轻量首选，矢量保真度高）**：
   ```bash
   # resvg（支持 2x 缩放与系统字体）
   resvg --zoom 2 --background white diagram.svg diagram.png

   # librsvg (rsvg-convert)
   rsvg-convert -z 2 -b '#ffffff' -o diagram.png diagram.svg
   ```
2. **无头浏览器（Playwright / Chromium，复杂 CSS / 混排折行最稳）**：
   - 将 SVG 嵌入最小白底 HTML 页面，以 `deviceScaleFactor: 2` 按 SVG 真实 `viewBox` 宽高截图导出 PNG。
3. **`@larksuite/whiteboard-cli`（若环境已装且仅作本地渲染）**：
   ```bash
   npx -y @larksuite/whiteboard-cli@^0.2.13 -i diagram.svg -f svg -o diagram.png
   ```

---

## 2. 上传前目视核验（不可跳过）

上传飞书前，**必须打开渲染后的 `diagram.png` 目视检查**：
- 无文字溢出卡片、无节点重叠、无箭头伸入卡片内部；
- 中英文混排无乱码/豆腐块、无奇怪断行，且语言与目标 FSD 正文 100% 一致；
- 虚线/点线/圆柱数据源与 Pill 标签均清晰可辨，背景无透明变黑问题。

---

## 3. 上传并插入飞书文档

使用 `lark-cli` 操作飞书云文档时，务必遵守相对路径规则（`@./相对路径`，传绝对路径会报 `unsafe file path`）。PNG 放在当前工作目录下（如 `./assets/fig01_user_journey.png`）。按文档现状选择一种工作流：

### 3a. 替换 `<callout>` 占位块

适用于 Placeholder 已映射为飞书高亮块的文档。

1. **先建映射表** `ID -> SVG/PNG -> 图注`（如 `FIG-01 -> fig01.svg/fig01_user_journey.png -> Figure: End-to-End User Journey`），逐项按 ID 定位块：
   ```bash
   lark-cli docs +fetch --as user --doc "<doc_url_or_token>" --scope keyword --keyword "FIG-01" --detail with-ids
   ```
   获取该 `<callout>` 占位块的 `block_id`。
2. **原位替换为图片 + 图注**（在 CWD 下执行）：
   ```bash
   lark-cli docs +update --as user --doc "<doc_url_or_token>" \
     --command block_replace --block-id "<callout_block_id>" \
     --doc-format markdown \
     --content $'![](@./assets/fig01_user_journey.png)\n\n*Figure: End-to-End User Journey*'
   ```

### 3b. 向已上传的 Markdown 文档插入 PNG

适用于本地 Markdown 已引用 PNG（或含文本占位）并已整篇上传、文档中**不一定存在 `<callout>` 块**的情况（含 `fsd-sketch` PNG）。

1. `docs +fetch --detail with-ids` 按图注、占位文本或相邻标题定位目标 `block_id`；不要假设存在 `<callout>`。
2. 按目标块类型选择操作：
   - **正确图片已在原位**（如随 Markdown 一并导入）：只核验，不重复插入。
   - **确认是占位块**（仅含占位文本）：才可 `block_replace` 为图片 + 图注（命令同 3a）。
   - **以标题或正文段落为锚点**：用 `--command block_insert_after --block-id "<anchor_block_id>"` 在其后插入图片 + 图注；**严禁**对标题或正文 `block_replace`（会删掉该块，破坏自动编号与引用）。
   - 仅需在文末追加时可用 `lark-cli docs +media-insert --as user --doc "<doc_url_or_token>" --file ./assets/fig01_user_journey.png`。

### 图注不重复

`lark-cli` 会把本地图片的 Markdown `alt` 转成图片说明。若下方另起图注段落，`alt` 必须留空（`![](@./...)`）；否则只保留 `alt` 一处图注，不再追加段落。

### 写后核验

- 确认返回 JSON 中 `ok == true`、`result == "success"`、`warnings == []`；
- 回读受影响范围，确认图片清晰可见、图注只出现一次且完整、原占位块或占位文本已清除。
