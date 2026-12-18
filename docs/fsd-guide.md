# 功能规格说明书（FSD）标准范本与编写指南

> 本文档是面向产品、方案与研发团队的通用功能规格说明书（Functional Specification Document, FSD）编写标准与范本。文档结构与写法遵循平台无关原则，可直接用于 Markdown、飞书、Notion、Confluence、Word 等任意协作平台。

---

## 编写核心原则

开始编写任何 FSD 前，先对齐以下四条铁律：

1. **以 User Journey 为主线，而非技术分层**
   - 严禁把同一个用户操作拆散到“数据模型 / UI / 应用逻辑 / 流程图 / 校验 / 权限 / 接口”等孤立章节中。
   - 按用户进入并使用功能的真实路径展开说明；业务规则、状态转换、校验与错误处理**就地内嵌**在触发它们的功能节点中。
   - 同一个 Use Case（UC）包含多个独立 Feature 时，**每个 Feature 均遵循相同的路径骨架独立展开**。
2. **哪里用到才在哪里讲（Just-in-Time Context）**
   - 符合读者认知心智：先让读者理解“系统帮用户做什么、怎么用”，再讲背后的治理与配置。
   - 业务参与体（如 AI Agents / 自动化执行角色）放在其所属业务总览的开头集中说明一次，后文不再重复切分。
   - 角色与权限矩阵（Access Control & User Roles）放在功能讲解之后的 **Configuration & Governance** 章节中统一说明。
3. **功能边界纯净（只写“做什么”，不写“代码怎么实现”）**
   - FSD 定义的是用户可见行为、业务契约、口径公式、状态规则与跨系统业务边界。
   - 明确移出 FSD 的工程/测试项（详见 [不纳入 FSD 的范围](#不纳入-fsd-的范围anti-scope)）：内部数据库表结构与字段长度、代码级类/钩子/插件扩展点、内部数据交换消息与内部 API 详细契约、数据迁移脚本、底层分析数仓模型、详细 QA Test Cases。
4. **组件级标准化表达 + 正文与制图分离**
   - 入口、Metric Cards、列表、表单、工作区、图表、固定章节报告、流程状态机、外部集成、权限、破坏性运维操作均使用固定模板，避免遗漏关键口径。
   - 写正文时不被截屏/画图打断：在视觉位先插入标准高亮块 Placeholder，正文定稿后再补图并替换。
   - **图文语言 100% 一致**：全英文 FSD 中的所有界面图、Sketch、流程图标签必须全英文；全中文 FSD 同理，严禁混杂。

---

## 不纳入 FSD 的范围（Anti-Scope）

以下内容归属技术设计文档（TDD / HLD / LLD）或测试计划（Test Plan），**不得写入 FSD**：

| 移出项 | 原因与归属 |
|---|---|
| 内部数据模型（DB 表名、字段类型/长度、索引） | 属于后端技术设计；FSD 只写用户可见的业务字段与业务规则。 |
| 功能扩展逻辑（代码扩展点、Hook、类名、插件内部方法） | 属于开发实现细节；FSD 只描述可配置规则与可见结果。 |
| 内部数据交换消息与内部 API 详细契约 | 仅当涉及**外部系统跨边界回调/状态同步**时，在对应功能节内描述业务级回调安全校验与状态映射，不罗列内部微服务接口。 |
| 数据迁移脚本与底层分析数仓模型 | 属于数据工程与实施交付文档。 |
| 详细 QA Test Cases / 单元测试步骤 | 属于测试计划与用例库，不占用 FSD 篇幅。 |

---

## FSD 标准文档范本

以下为可直接复用的标准 FSD 骨架。带 `（按需选填）` 标记的章节若无实质内容直接省略，不保留空壳标题。

---

### FSD 标题格式

`FSD: {编号}: {Function-name} (Draft)`

### 文档元信息与治理头

**功能规格说明书（FSD）**

| 元信息项 | 填写内容 |
|---|---|
| Business domain / workflow（业务领域／工作流） | `{业务领域与工作流名称}` |
| Function ID and description（功能标识与描述） | `{用例编号、功能名称与一句话定位}` |
| Organization / project name（组织／项目名称） | `{组织／项目名称}` |
| Date（日期） | `{YYYY/MM/DD}` |

#### Approval roles and sign-off basis（审批角色与签署依据）

| Role | Sign-off confirmation |
|---|---|
| Author（编写人） | 确认本文档按照项目文档管理流程编制，已纳入相关参与方意见，并已完成审阅与校对。 |
| Solution owner or architect（方案负责人或架构师） | 代表所属业务领域／工作流，确认本 FSD 符合交付物验收标准。 |
| Development lead or development manager（开发负责人或开发经理） | 代表开发团队，确认本 FSD 清晰无歧义且符合研发实现与验收标准。 |

> 包含签署记录的主版本保存在项目统一的文档管理平台中。

#### Revision history（修订记录）

| Version | Date | Author | Reason for revision |
|---|---|---|---|
| v0.1 | `{YYYY/MM/DD}` | `{编写人}` | Initial draft（初稿） |
| v0.2 | `{YYYY/MM/DD}` | `{编写人}` | `{评审轮次与核心修订摘要}` |

#### Contents（目录）

> **强制规则**：目录总览必须与正文各级标题 **100% 同步**，定稿前逐条核对。这里的「同步」指章节**编号**与**标题文字**一致（例如正文 `# 1 Background` 对应目录左列 `1. Background`）。正文标题保持 `# 1 Background` 这种写法（数字与标题之间只有空格，没有句点）；左列的句点只是目录表的格式，不要改正文标题去加句点，也不要因为两者看起来不同而把目录里的句点去掉。若输出或转存到飞书，正文自动编号与目录 XML 映射详见 `skills/fsd-feishu/references/feishu-doc-formatting.md`。

**目录表排版（强制）**：`Contents` 是一张两列总览表（`Section | Content`）。每个一级章节只占一行；右列各条下级标题写在同一单元格内。必须遵守：

1. **左列一级标题**：写成「数字 + 英文句点 + 空格 + 标题」，例如 `2. Solution design`，不要写成 `2 Solution design`（缺句点）。用普通文本写出这一整串；不要用单元格内的有序列表自动编号，否则界面上句点容易丢失。
2. **右列次级标题**（如 `2.1 Functionality`、`2.2 Configuration & Governance`，以及 `1.1` / `1.2` / `1.3`）：**加粗**，各占一段，顶格、不缩进。右列不要用项目符号或有序列表。
3. **右列再次级标题**（如 `2.1.1 User Journey`、`2.1.2 Feature 1: …`）：每一项各占一段；段首用恰好两个全角空格（`　`，U+3000）向右缩进；不加粗。不要用项目符号或有序列表，以免和 `2.1.1` 这种编号冲突。
4. 默认产出是 Markdown：标准表格单元格不能真正分段，因此右列各条在同一单元格内用 `<br>` 分隔。渲染结果和飞书里不得出现字面量 `<br/>` 文本。落到飞书时，由 `fsd-feishu` 将 `<br>` 分隔的每一项转为独立 `<p>`（详见 `skills/fsd-feishu/references/feishu-doc-formatting.md`）。禁止把同一单元格里的多级条目用空格或全角空格横排挤在一行，也禁止把每个下级标题拆成独立表行。

Markdown 写法（每个一级章节只占一行，右列用 `<br>` 分隔；这是默认产出，请按此抄写，不要把右列拆成多行表）：

| Section | Content |
|---|---|
| 1. Background | **1.1 Business background**<br>**1.2 Dependencies**<br>**1.3 Assumptions & Related Links**（按需） |
| 2. Solution design | **2.1 Functionality**<br>　　2.1.1 User Journey<br>　　2.1.2 Feature 1: `{核心功能名称}`<br>　　2.1.3 Feature 2: `{核心功能名称}`<br>　　…（同 Case 多功能按统一结构依次展开）<br>**2.2 Configuration & Governance**<br>　　2.2.1 Access Control and User Roles<br>　　2.2.2 Settings Entry and Global Rules<br>　　2.2.3 `{配置项 A / B / C}`<br>　　2.2.4 Maintenance and Destructive Operations（按需） |

渲染后（以及飞书中）应呈现为下面这样。这是可读示例，不是另一张要照抄的 Markdown 表：

```text
1. Background          **1.1 Business background**
                       **1.2 Dependencies**
                       **1.3 Assumptions & Related Links**（按需）

2. Solution design     **2.1 Functionality**
                       　　2.1.1 User Journey
                       　　2.1.2 Feature 1: {核心功能名称}
                       　　2.1.3 Feature 2: {核心功能名称}
                       　　…（同 Case 多功能按统一结构依次展开）
                       **2.2 Configuration & Governance**
                       　　2.2.1 Access Control and User Roles
                       　　2.2.2 Settings Entry and Global Rules
                       　　2.2.3 {配置项 A / B / C}
                       　　2.2.4 Maintenance and Destructive Operations（按需）
```

---

### 1 Background（背景与边界）

#### 1.1 Business background（业务背景）

##### Business scenario（业务场景）
- 用 1~2 段说清：当前业务痛点是什么？新功能/系统从整体上如何运作来解决该痛点？
- 避免写成空泛口号，需明确核心用户角色与高频作业场景。

##### Functional goals（功能目标）
- 用 3~5 条简洁、可验证的条目列明本期要达成的业务目标（例如：聚合降噪、证据化结论、自动闭环、可量化指标等）。

##### Scope of this phase（本期范围）
- 按核心能力分组，以精炼要点写明**本期包含什么**以及（必要时）**明确不包含什么**。
- **注意**：本节**不放置**阶段汇总表（如 `Business Stage | User Goal | System Responsibility`），所有阶段拆解统一归口至 `2.1.1 User Journey`，避免前后重复维护。

#### 1.2 Dependencies（依赖关系）

仅列明强依赖的外部平台、上下游系统、内置能力或前置配置：

| Dependency | Purpose |
|---|---|
| `{宿主应用 / 平台能力}` | `{提供什么承载能力或内置组件}` |
| `{外部系统 / 连接器}` | `{读取什么数据、触发什么动作或接收什么回调}` |

#### 1.3 Assumptions & Related Links（假设条件与相关链接，按需选填）

- 仅当方案成立依赖明确前提假设，或需要引用客户规范/外部产品说明时填写；无实质内容则省略本节。

---

### 2 Solution design（方案设计）

> **结构说明**：方案设计只分为两大主干——**2.1 Functionality（功能设计）**与 **2.2 Configuration & Governance（配置与权限治理）**。大屏看板、运营报表等专项用户界面在概念上均属于 `2.1 Functionality` 下的功能模块；仅当某独立交付面需单独拆分签收时，才可作为特例平级单列一节。

#### 2.1 Functionality（功能设计）

##### 2.1.1 User Journey（端到端用户旅程）

先建立读者的全局视角，串联跨角色、跨系统（及数字员工/自动化）的完整旅程：

1. **一句话导语**：概括该端到端旅程连接了哪些核心环节。
2. **端到端 User Journey 图**：插入泳道流程图（或 Placeholder），按编号阶段（`01 / 02 / 03 ...`）展示各参与角色/系统之间的交互流转。
3. **Journey Breakdown（唯一权威阶段拆解表）**：
   - 保持「一句话导语 + 端到端旅程图 + 唯一权威阶段拆解表」结构；表中阶段名称必须与旅程图**完全一致**，旅程图更新时必须同步更新本表。
   - 阶段名称须一眼看懂，**不必压成四个字**。
   - 每个阶段必须答清五件事：本环节做什么/目标是什么、谁在做及涉及哪些系统、入口（从哪来 / 怎么触发）、这一步实际发生了什么、出口与如何流转到下一环节。默认采用以下五列：

| 环节与目标 | 谁在做 / 涉及系统 | 入口（从哪来 / 怎么触发） | 这一步实际发生了什么 | 出口与下一环节流转 |
|---|---|---|---|---|
| 1. `{一眼看懂的阶段名称}`：`{本环节目标}` | `{参与角色 / 涉及系统}` | `{前置来源 / 触发条件}` | `{关键动作、判定与系统支撑要点，可引用对应章节}` | `{产出结果与下一环节流转}` |
| 2. `{一眼看懂的阶段名称}`：`{本环节目标}` | `{参与角色 / 涉及系统}` | `{承接上一环节出口 / 触发条件}` | `{关键动作、判定与系统支撑要点}` | `{产出结果、闭环条件或下一环节流转}` |

**分支流转写法（强制）**：当某个环节分叉进入两个及以上后续环节时，在旅程图上直观呈现分叉，在表中用条件文字与图对齐；**不得**发明特殊的“if 线”格式（不新增表列、不新增排版样式、不定义特殊连线类型）：

- **上一环节的「出口与下一环节流转」**：必须写清全部去向，采用如下句式：`若 {a} → 进入{环节 A}；若 {b} → 进入{环节 B}`。
- **后续各行的「入口」**：只写进入**本环节**的那条条件（例如环节 A 所在行的入口写 `上一环节出口后，若 {a}，则进入本环节`，`{b}` 路径写在环节 B 所在行的入口）；**严禁**把分叉的多条分支塞进同一行的「入口」，也不得在本行「入口」复述另一条分支。

##### 2.1.2 Feature N: `{功能名称}`（单 Case 多功能重复展开模板）

> 当一个 Use Case 包含多个功能模块（如核心工作台、运营分析报表、监控大屏等）时，**每个功能均按以下统一节奏展开**，不跳步、不把同一功能的逻辑切到别处。

1. **业务总览与参与体（Just-in-Time，按需）**
   - 用一段话说明本功能的定位与边界（尤其当存在容易混淆的相邻页面时，明确“这里看什么、和隔壁页有什么区别”）。
   - 若本业务域引入特殊系统参与体（例如多个 AI Agents / 自动化代理），**在本业务总览开头用一张表集中定义职责**，后文不再重复切分：
     `| Actor / AI Agent | Stage Owned | Core Responsibilities |`
2. **Entry Path（入口路径）**
   - 遵循 [组件模板 1：Entry Path](#1-entry-path入口导航)。
3. **按用户操作路径展开的界面与能力子节**
   - 遵循页面的自然阅读与操作动线（从上到下、从左到右、从列表到详情、从触发到闭环），选用对应的 [组件级写作模板](#组件级写作模板) 逐块编写。
   - **每个界面/模块必须先写 Purpose（让用户来看/做什么用）**，再放原型图，再给结构化表格与交互规则——切忌只罗列“页面里有哪些元素”却不说明用途。
   - **规则与异常就地内嵌**：支撑本功能的业务流程、计算口径、时间窗口、状态机、错误提示与外部系统回调，全部紧贴在对应功能节点中写清。

---

#### 2.2 Configuration & Governance（配置与权限治理）

所有面向管理员的配置、权限控制与运维保护统一收口在本章，符合“先懂业务功能，再看权限与后台配置”的读者心智。

##### 2.2.1 Access Control and User Roles（访问控制与用户角色）
- 遵循 [组件模板 10：Access Control and User Roles](#10-access-control-and-user-roles角色与权限矩阵)。
- 明确说明多租户/工作空间数据隔离边界（例如原始证据仅同空间已认证成员可见）。

##### 2.2.2 Settings Entry and Global Rules（配置入口与全局规则）
- 说明配置页入口（面包屑 + 截图）与角色可见性（如仅 Administrator / Workspace Owner 可见）。
- 用一张导航表列出全部配置菜单分组与用途：`Navigation Group | Menu Item | Purpose`。
- 写清**全局交互规则**：未保存变更提示与离开确认弹窗文案（如 `"Discard unsaved changes?"`）、放弃变更行为、保存后是否立即生效（无需单独发布步骤）。

##### 2.2.3 `{配置页 A / B / C}`
- 每个配置页面（数据源、外部系统集成、看板参数、定时任务等）按 [组件模板 4：Form & Settings Page](#4-form--settings-page表单--配置页) 的三段式结构编写。

##### 2.2.4 Maintenance and Destructive Operations（维护与破坏性操作，按需）
- 涉及数据重置、批量清理、不可逆删除等功能时，遵循 [组件模板 11：Maintenance & Destructive Operations](#11-maintenance--destructive-operations维护与破坏性操作)。

---

## 组件级写作模板

编写具体页面与功能模块时，按组件类型套用固定模板，确保口径完整、格式统一。

> **唯一权威来源**：11 类组件模板的完整结构与表格列定义统一维护在 [`skills/fsd-writer/references/component-templates.md`](../skills/fsd-writer/references/component-templates.md)，本指南不再重复全文，避免两处内容漂移。

| # | 组件类型 | 核心要求速览 |
|---|---|---|
| 1 | **Entry Path（入口导航）** | 面包屑路径 → 入口红框标注图 → 默认落脚页与按角色可见性 |
| 2 | **Metric Cards（统计指标卡组）** | 统一称 Metric Cards；逐卡拆表写清公式、统计窗口与空值留白规则 |
| 3 | **List & Table View（列表 / 工作队列）** | 列定义表 + 搜索/筛选/排序 + 行点击目标 + 空态与加载失败 |
| 4 | **Form & Settings Page（表单 / 配置页）** | 三段式：顶部状态与原型图 → `Field \| Description & Constraints \| Example / Note` → 交互与校验 |
| 5 | **Detail Workspace & Tabs（分栏 / 多 Tab 工作区）** | 4 步结构：Purpose & Entry → 原型图 + Zone Map → 逐区展开（操作随区走）→ 跨区联动与异常 |
| 6 | **Analytical Charts（分析 / 趋势图表）** | 统计周期、系列公式与基线、缺日期留白不补零、交互模式 |
| 7 | **Report / Generated Document（报告 / 生成式文档）** | 固定章节规格表必填；保存后联动、只读追问边界、失败与取消 |
| 8 | **Process Flow & State Machine（流程 / 时间窗口 / 状态机）** | 触发条件、判定表、异常分支、多计时器边界表、全部合法状态与终止路径 |
| 9 | **External Integration & Callback（外部集成与回调）** | 唯一权威状态映射表 + 回调鉴权与防伪造校验表 |
| 10 | **Access Control and User Roles（角色与权限矩阵）** | 数据可见边界 + `Role \| Access Scope \| Allowed Capabilities` |
| 11 | **Maintenance & Destructive Operations（维护与破坏性操作）** | `Clears / Keeps / Post-action Behavior` 影响表 + 二次确认与生产护栏 |

---

## 视觉 Placeholder 约定（正文与制图分离）

写 FSD 正文时，**不要中途停下来截屏或画图**，统一在目标图位插入以下平台无关的高亮块占位符（Markdown Callout；导入飞书时对应 `<callout>`，导入 Notion 时对应 Callout Block）：

```markdown
> [!NOTE] [VISUAL-PLACEHOLDER | ID: FIG-01 | TYPE: sketch | LANG: English]
> - **目标视图**：`{页面或组件名称}`
> - **视觉类型**：`entry-screenshot`（入口红框标注图，推荐 Sketch 制作/导出，必要时可微调位置关系避免下拉框等遮挡关键入口）/ `sketch`（干净界面原型）/ `diagram`（泳道图/流程图/状态图）
> - **展示状态**：`{需呈现的数据状态、选中页签、典型示例值}`
> - **标注与画幅要点**：`{需高亮的按钮或路径、视口宽度要求、严禁出现脏数据或截断}`
> - **回填图注**：`Figure: {Module} — {View Name}`
```

---

## 定稿前核心自检要点

文档交付评审前，必须确认以下底线已全部满足（完整分级清单见 `skills/fsd-writer/references/qa-checklist.md`）：

1. **目录与正文 100% 同步**，无空壳章节，无重复描述。
2. **所有状态枚举全篇唯一**：列表、详情页、Dashboard 与外部系统映射使用完全一致的状态词。
3. **跨系统联动闭环**：人工关闭、规则关闭、超时过期对外部工单/关联对象的影响各自写清，无模糊地带。
4. **每个页面/Tab 先写 Purpose，再写内容**，且明确 Entry Path 与相邻视图边界。
5. **计算口径完整**：每个指标写清公式、统计窗口、时间归属字段、分母为 0 / 缺值留白规则，以及客户基线参数的可配置性。
6. **高危操作有护栏**：清理/重置/删除写清清理范围、保留范围、二次确认与生产防护。
7. **无开发实现与测试用例泄漏**：无内部表结构、代码类名、内部 API 细则或 QA 用例。
8. **图文语言 100% 一致**，所有 `VISUAL-PLACEHOLDER` 已补图替换，所有待业务拍板事项均已显式标出 `*[Open Check: ...]*`。
9. **口径唯一且无冲突**：状态与结论是两套枚举；同一公式只在 FSD 中定义一次，不以技术文档为「唯一来源」；输入材料间的冲突已列为 Open Check，未被写成本期范围或默认值。
10. **引用有效**：所有「见 X.X」均可找到目标，版本修订撤销的功能无残影。
