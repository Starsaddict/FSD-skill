# 本地 SVG 转高清 PNG 并上传飞书文档指南

当研发或产品在本地使用 `fsd-diagram` 产出了标准 SVG 图表，并希望以**静态高清图片**形式插入飞书云文档时（相比原生画板，渲染效果 100% 保真、不受画板节点与点线/圆柱导出限制），遵循本指南。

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
   resvg --zoom 2 diagram.svg diagram.png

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

## 3. 上传并替换飞书文档中的 Placeholder

使用 `lark-cli` 操作飞书云文档时，务必遵守相对路径规则（`@./相对路径`，传绝对路径会报 `unsafe file path`）：

1. **定位目标 Placeholder 块**：
   ```bash
   lark-cli docs +fetch --as user --doc "<doc_url_or_token>" --scope keyword --keyword "FIG-01" --detail with-ids
   ```
   获取该 `<callout>` 占位块的 `block_id`。
2. **原位替换为图片 + 图注**：
   - 将准备好的 PNG 放在当前工作目录下（如 `./assets/fig01_user_journey.png`）。
   - 使用 `docs +update --command block_replace` 将占位高亮块替换为图片块与下方图注段落（XML 或 Markdown 均可）：
     ```bash
     # Markdown 模式示例（在 CWD 下执行）
     lark-cli docs +update --as user --doc "<doc_url_or_token>" \
       --command block_replace --block-id "<callout_block_id>" \
       --doc-format markdown \
       --content $'![Figure: End-to-End User Journey](@./assets/fig01_user_journey.png)\n\n*Figure: End-to-End User Journey*'
     ```
   - 如仅需在文档末尾追加图片，也可使用 `lark-cli docs +media-insert --as user --doc "<doc_url_or_token>" --file ./assets/fig01_user_journey.png`。
3. **写后核验**：
   - 确认返回 JSON 中 `ok == true`、`result == "success"`、`warnings == []`；
   - 回读文档或用飞书预览确认图片清晰可见、图注完整、原 `VISUAL-PLACEHOLDER` 高亮块已彻底清除。
