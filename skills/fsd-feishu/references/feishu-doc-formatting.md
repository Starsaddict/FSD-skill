# 飞书云文档统一格式与发布核验规范

本文件规范 FSD 在**飞书云文档（Docx / Wiki）**中的排版落地与发布前核验，只做平台格式映射，不改变任何业务口径规则。

---

## 1. 正文标题与自动编号

**正文标题必须用飞书自动编号，禁止在标题文字里手写章节号。** 在飞书界面中表现为「对应级别标题 + 有序列表」；用 `lark-cli` 写入 DocxXML 时，等价写法是给标题加上 `seq="auto"`，标题文字只保留名称。无论「直接在飞书里写 FSD」还是「先写 Markdown 再转存到飞书」均须遵守。

- Markdown 源里的标题带章节号（如 `# 1 Background`、`## 1.1 Business background`、`### 2.1.1 User Journey`），**写入飞书时必须去掉手写编号**，防止与自动编号叠号或在增删章节后错号。
- 映射规则：

  | Markdown 源 | 飞书正文标题（正确） | 错误写法 |
  |---|---|---|
  | `# 1 Background` | `<h1 seq="auto">Background</h1>` | `<h1>1 Background</h1>`、`<h1>1. Background</h1>`、误写成 `<h2 seq="auto">`（会显示成 `1.1`）、无 `seq="auto"` |
  | `## 1.1 Business background` | `<h2 seq="auto">Business background</h2>` | 标题文字留 `1.1`，或误写成 `<h3 seq="auto">` |
  | `### 2.1.1 User Journey` | `<h3 seq="auto">User Journey</h3>` | 标题文字留 `2.1.1`，或误写成 `<h4 seq="auto">` |

- **标题层级对齐**：文档名称放 `<title>`（不加 `seq`）；`#` → `h1`、`##` → `h2`、`###` → `h3`，连续不跳级。
- **不加自动编号的标题**：Markdown 源里本身无章节号的小标题（如 `Business scenario`、`Functional goals`）以及不进编号体系的标题（如「附：待确认事项」），只设标题级别，**不加 `seq="auto"`**，也不手写编号。
- **例外**：`Contents` 目录表是普通表格，单元格内仍手写编号（如左列 `1. Background`），不套用自动编号标题。
- **正文交叉引用**：正文中的「见 2.1.4」在飞书中优先改为**标题锚点链接**，确保章节调整后仍可跳转。

---

## 2. 目录表（`Contents`）XML 排版

`Contents` 目录表在飞书中可省略（改用飞书自带目录）；若保留，排版规则以 [`docs/fsd-guide.md`](../../../docs/fsd-guide.md) 的 Contents 节为唯一标准，落到飞书 DocxXML 时按以下规则映射：

- **表结构**：两列（`Section` / `Content`），每个一级章节占一行，单元格 `vertical-align="top"`；不把下级标题拆成独立表行。
- **左列**：普通段落写带句点的一级标题，例如 `<p>1. Background</p>`、`<p>2. Solution design</p>`。**禁止**使用单元格内有序列表（`<ol><li seq-marker="2. ">...</li></ol>`，飞书界面容易丢句点）。左列不留空段落。
- **右列**：将 Markdown 源里用 `<br>` 分隔的每一项转为独立 `<p>`，不用列表，渲染结果中**不得出现字面量 `<br/>`**，也不得把多级条目挤在同一行：
  - 次级标题（`1.1` / `1.2` / `2.1` / `2.2`）：加粗、顶格、各占一段：`<p><b>2.1 Functionality</b></p>`。
  - 再次级标题（`2.1.1` / `2.1.2`）：不加粗、各占一段，段首恰好**两个全角空格（`　`，U+3000）**：`<p>　　2.1.1 User Journey</p>`。
- **增量更新**：修订目录表时仅用 `block_replace` 替换该表格块，不要 `overwrite` 整篇文档。

右列 XML 示例：

```xml
<td vertical-align="top">
  <p><b>2.1 Functionality</b></p>
  <p>　　2.1.1 User Journey</p>
  <p>　　2.1.2 Feature 1: {核心功能名称}</p>
  <p><b>2.2 Configuration &amp; Governance</b></p>
  <p>　　2.2.1 Access Control and User Roles</p>
</td>
```

---

## 3. Open Check 与 Placeholder 承载

- **Open Check**：正文中的 `*[Open Check: ...]*` 可转为锚定在对应原文上的**飞书评论**，便于评审人就地回复与解决；无论是否转为评论，**文末 Open Check 汇总表必须保留**（编号、事项、影响章节、当前处理），评论解决后同步更新汇总表。材料冲突清单同此处理。
- **Placeholder**：`VISUAL-PLACEHOLDER` 映射为飞书高亮块 `<callout emoji="🖼️">...</callout>`；补图后替换为上传的图片块（参见 `references/svg-to-png-upload.md`）或可选原生画板，**删除高亮块**，在图片下方普通段落保留与正文语言一致的图注。

---

## 4. 发布前清理与写后回读核验清单

1. **清除修订残留**：已删除段落直接删掉，不留删除线或批注式修改痕迹；历史变更交由「修订记录」表与飞书版本历史承担。
2. **时区口径**：涉及跨时区比较、按工单时区展开等业务规则属于业务口径，保留并在假设或全局规则中集中声明一次，不逐处重复。
3. **写后必须回读核验**：
   - **正文自动编号核验**：凡 Markdown 带章节号的标题均已带 `seq="auto"` 且层级对应（`#`→`h1`、`##`→`h2`、`###`→`h3`），标题文字无手写 `1`/`1.1` 前缀，**屏幕上显示的编号与 Markdown 源完全一致**（例如 `Background` 必须显示为 `1`，不能误成 `1.1`）；
   - **目录表核验**（如保留）：左列可见 `N. Title` 句点，右列为多个独立 `<p>` 且零字面量 `<br/>`，目录编号与正文自动编号 100% 同步；
   - **版面核验**：飞书预览检查表格列宽、长表折行、图片清晰度与图注完整性。
