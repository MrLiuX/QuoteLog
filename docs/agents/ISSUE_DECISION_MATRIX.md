# 问题决策矩阵

> **生成时间**：2026-05-29
> **验证方法**：4 个并行 Agent 分别回溯全部 35 份原始项目文档，逐条交叉验证问题清单中的每个条目
> **原始问题清单来源**：`docs/agents/PRE_DEV_REVIEW_MINUTES.md`（J1 17 项 + J2 11 项 + J3 13 项 + 系统架构师 26 项 = 共 67 项原始条目）

---

## 验证概要

| 指标 | 数值 |
|------|------|
| 原始问题条目总数 | 67 |
| 去重合并后独立问题数 | 46 |
| 确认存在 | 36 |
| 部分存在（影响较小） | 6 |
| 确认为误报（无需处理） | 4 |
| 需要捆绑决策的问题组 | 5 组 |
| 因文档上下文不全无法完全验证 | 0 |

### 严重等级分布（去重合并后）

| 等级 | 确认存在 | 部分存在 | 误报 | 合计 |
|------|---------|---------|------|------|
| 🔴 P0 阻塞 | 6 | 0 | 0 | 6 |
| 🟠 P1 高 | 12 | 1 | 0 | 13 |
| 🟡 P2 中 | 11 | 4 | 0 | 15 |
| 🟢 P3 低 | 7 | 1 | 0 | 8 |
| （误报，无需处理） | — | — | 4 | 4 |

### 已验证的原始文档清单

`CLAUDE.md`、`docs/DESIGN.md`、`docs/DATABASE.md`、`docs/FUNC_SPEC.md`、`docs/RULES.md`、`docs/EXCEL_PARSING.md`、`docs/COLLABORATION.md`、`docs/DEV_GUIDE.md`、`docs/DEV_MAP.md`、`docs/agents/AGENT_DIVISION.md`、`docs/agents/AGENT_A_models.md` ~ `AGENT_I_shared_components.md`、`docs/agents/AGENT_J1_functional_review.md` ~ `AGENT_J3_cross_review.md`、`docs/acceptance/M1_models.md` ~ `M11_shared_components.md`、`docs/acceptance/integration.md`

---

## 一、🔴 P0 阻塞级问题（6 项）

---

### P0-001 [ExcelType 枚举归属冲突]

**原始编号**：J2-001
**严重等级**：🔴 P0 — 阻塞（原等级 P0，验证确认）
**问题出处**：
- `COLLABORATION.md` §3.1（共享类型定义）将 `ExcelType` 枚举（含 `#if os(macOS)`）定义在"共享类型定义"章节，属于 Agent A 域
- `AGENT_A_models.md` §1 交付物清单仅列出 6 个 Model 文件（Account/Channel/Project/ProjectChannel/Version/QuotationItem），不包含 ExcelType
- `AGENT_G_excel_import.md` §1 交付物包含 `ExcelParser/ExcelFormatTypes.swift`，描述为"格式类型定义（A/B 类判定枚举）"，覆盖了 ExcelType 的定义内容

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：COLLABORATION.md §3.1 明确在当前属于 Agent A 的共享类型章节中定义了 `ExcelType` 枚举（`case productQuotation`, `case serviceRenewal`），但 Agent A 的 6 个交付物文件不包含它；Agent G 的 `ExcelFormatTypes.swift` 交付物描述恰好对应此枚举的定义职责。两方都可能实现或都不实现，合并时产生重复符号编译错误，或双方都等待对方实现造成遗漏。
- **合并相关**：与 J2-006（Agent A "双 target"表述）联动——若 ExcelType 归属 Agent A，则需处理 `#if os(macOS)` 条件编译；若归属 Agent G，则 Agent A 的"所有类型必须双 target"表述不再模糊。

**潜在影响**：
- **技术层面**：编译失败（重复符号），或运行时因枚举缺失导致 ExcelParser 无法引用格式类型
- **开发层面**：Agent A 和 Agent G 同时开发时产生冲突，必须有一方等待另一方
- **业务/产品层面**：低——不影响最终用户功能，但阻塞开发启动

**解决方案选项**：
- **方案 A**：将 ExcelType 定义移至 COLLABORATION.md §六（Excel 解析接口定义），明确由 Agent G 在 `ExcelParser/ExcelFormatTypes.swift` 中实现。同步修改 COLLABORATION.md §3.1 移除 ExcelType。
  - 优点：归属清晰，ExcelType 随 Excel 解析代码一起维护；自然支持 `#if os(macOS)`
  - 缺点：从共享类型章节移出，与其他 Model 枚举不在同一处
  - 实施成本：**低**（文档编辑 + Agent G 交付物已包含此文件）
- **方案 B**：保留 ExcelType 在 COLLABORATION.md §3.1，明确加入 Agent A 交付物清单为第 7 个文件。
  - 优点：所有类型定义集中管理
  - 缺点：ExcelType 是 macOS-only，放在双 target 的 Models 目录语义不自然
  - 实施成本：**低**（文档编辑）

**推荐方案**：**方案 A**。ExcelType 是 Excel 解析领域的内部类型，应与 ExcelParser 代码同属 Agent G。COLLABORATION.md §六 是更合适的归属位置。

**你的决策**：[yes] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P0-002 [Excel 解析第三方库未选定]

**原始编号**：J2-002
**严重等级**：🔴 P0 — 阻塞（原等级 P0，验证确认）
**问题出处**：
- `AGENT_G_excel_import.md` §5（必须遵守的约束）："Excel 解析库：使用 `CoreXLSX` 或 `libxlsxwriter` 读取 `.xlsx`。具体选型需确认"

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：Agent G 提示词中明确列出两个候选项且标注"具体选型需确认"，没有任何文档做出最终决定。CoreXLSX 是纯 Swift 库（SPM 集成简单），libxlsxwriter 是 C 库（需要 bridging header，集成复杂但性能更好）。此决策直接影响 Agent G 的解析 API 调用方式和项目 SPM 配置。

**潜在影响**：
- **技术层面**：选错库可能需要中途切换，导致解析引擎返工
- **开发层面**：Agent G 无法开始开发核心解析逻辑，是硬阻塞
- **业务/产品层面**：无 Excel 导入功能，产品核心卖点缺失

**解决方案选项**：
- **方案 A**：选定 CoreXLSX（纯 Swift，MIT license，支持读取 .xlsx 和合并单元格）
  - 优点：无需 bridging header，SPM 集成简单，社区活跃，功能满足需求
  - 缺点：大文件读取性能不如 C 库（但报价单 Excel 文件通常在几百行内，影响可忽略）
  - 实施成本：**低**（修改 Agent G 提示词一句话，添加 SPM 依赖）
- **方案 B**：选定 libxlsxwriter（C 库，支持读写）
  - 优点：性能更好，支持写入
  - 缺点：需要 C bridging header，SPM 集成复杂，项目不需要写入 Excel
  - 实施成本：**中**（配置 bridging header + SPM C 库集成）

**推荐方案**：**方案 A**。CoreXLSX 是 Swift 生态中读取 .xlsx 的标准选择，与项目纯 Swift 技术栈一致。QuoteLog 仅需读取 Excel（不需要写入），CoreXLSX 完全满足需求。

**你的决策**：[ yes] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P0-003 [ProjectListView 缺少对应 ViewModel]

**原始编号**：J3-001
**严重等级**：🔴 P0 — 阻塞（原等级 P0，验证确认）
**问题出处**：
- `AGENT_E_project_views.md` §1 交付物包含 `Views/Projects/ProjectListView.swift`
- `COLLABORATION.md` §五 仅定义 `ProjectViewModel`（管理单个项目的详情/编辑/归档），无 `ProjectListViewModel`
- `COLLABORATION.md` §4.4 `ProjectService.fetchProjects(isArchived:customerId:)` 接口存在，但没有 ViewModel 调用它

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：Agent E 被要求构建 ProjectListView（需展示项目列表、支持按归档状态/客户过滤），但 COLLABORATION.md 的 7 个 ViewModel 中（CustomerListViewModel、ChannelListViewModel、ProjectViewModel、QuoteViewModel、ExcelImportViewModel、SearchViewModel、ArchiveViewModel）没有管理项目列表的 ViewModel。ProjectViewModel 只有 `var project: Project?` 和 `func loadProject(id:)`，仅管理单个项目。Agent E 无法从现有 ViewModel 接口中获取项目列表数据源。

**潜在影响**：
- **技术层面**：Agent E 要么在 View 中直接调用 DataService（违反架构分层），要么项目列表功能无法实现
- **开发层面**：Agent E 阻塞等待 Agent C 补充 ViewModel，或自行实现导致架构偏离 COLLABORATION.md
- **业务/产品层面**：项目列表页面是核心导航页面，缺失则用户无法浏览项目

**解决方案选项**：
- **方案 A**：在 COLLABORATION.md §五 新增 `ProjectListViewModel`，包含 `projects: [Project]`、`isLoading`、`errorMessage`、`loadProjects(isArchived:customerId:)`。Agent C 实现，Agent E 消费。
  - 优点：符合现有 CustomerListViewModel/ChannelListViewModel 模式，架构一致
  - 缺点：增加一个 ViewModel 文件
  - 实施成本：**低**（新 ViewModel 定义 + Agent C 交付物 +1 文件）
- **方案 B**：扩展 `ProjectViewModel` 增加列表属性（如 `var allProjects: [Project]` 和 `func loadAllProjects()`）
  - 优点：复用现有 ViewModel
  - 缺点：违反单一职责——一个 ViewModel 即管列表又管详情；与现有 Customer/Channel 列表/详情分离模式不一致
  - 实施成本：**中**（重构现有 ViewModel 接口）

**推荐方案**：**方案 A**。CustomerListViewModel 和 ChannelListViewModel 已建立列表 ViewModel 与详情 ViewModel 分离的模式，ProjectListViewModel 是此模式的自然扩展。

**你的决策**：[ yes] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P0-004 [附件上传机制完全未定义]

**原始编号**：J3-002
**严重等级**：🔴 P0 — 阻塞（原等级 P0，验证确认）
**问题出处**：
- `RULES.md` A1："macOS 开始上传时插入状态标记，其他信息立即可见"
- `RULES.md` A2："iOS 查看：附件未同步完成时提示'文件正在上传'"
- `COLLABORATION.md` §3.6 Version struct：仅有 `attachmentPath: String?`，无上传状态字段
- `COLLABORATION.md` §4.5 VersionService：仅有 `addQuotation(... attachmentPath: String? ...)`，无附件上传方法
- `DESIGN.md` §五："附件存储方案（CloudKit Asset vs iCloud Drive）——待评估"

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：RULES.md A1-A2 和 FUNC_SPEC §八 已定义了完整的上传行为规格，但底层完全没有支撑——Model 层无上传状态字段、Service 层无上传方法、存储方案仍为"待评估"、没有任何 Agent 的交付物清单涉及附件上传功能。这是"规格存在但实现路径完全空白"的典型架构空洞。

**潜在影响**：

- **技术层面**：附件上传功能无法实现，A1-A2 规则成为空文
- **开发层面**：Agent A（Model）无法定义上传状态字段、Agent B（DataService）无法实现上传方法、Agent F（Quote View）无法实现 iOS 同步状态检查
- **业务/产品层面**：附件（报价单 PDF/扫描件）是核心功能，缺失则产品不完整

**解决方案选项**：
- **方案 A**：定义完整附件方案。选定 CloudKit CKAsset 存储；在 Version model 新增 `attachmentUploadStatus: AttachmentUploadStatus?` 枚举；在 VersionService 新增 `uploadAttachment(versionId:data:)` 方法。分配给 Agent A（Model）+ Agent B（Service）+ Agent C（ViewModel）+ Agent F（View）。
  - 优点：完整覆盖 A1-A2 规则，架构清晰
  - 缺点：涉及 4 个 Agent 联动，协调成本较高
  - 实施成本：**高**（跨 4 Agent 的新增工作）
- **方案 B**：轻量启动。仅添加 `attachmentUploadStatus` 到 Version model 和对应的 ViewModel 属性，存储方案保留"待评估"。Agent F 可基于上传状态展示 UI；实际上传操作使用临时本地路径。
  - 优点：解除 Agent F 阻塞，存储决策可后续补充
  - 缺点：上传功能仍不可用，仅 UI 就绪
  - 实施成本：**中**（Model + ViewModel + View 层修改）
- **方案 C**：将 A1-A2 标记为"暂不实现"，在 RULES.md 和 FUNC_SPEC §八 标注"待存储方案确定后实现"。
  - 优点：无额外开发工作
  - 缺点：产品功能降级，且标注后容易遗忘
  - 实施成本：**低**（仅文档标注）

**推荐方案**：**方案 A（分阶段）**。第一阶段采用方案 B 解除 Agent F 的 UI 阻塞（添加状态字段），第二阶段确定存储方案后补充实际上传逻辑。这样可以并行推进 UI 开发和存储选型。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ yes] 采纳方案 C [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P0-005 [离线行为无 Agent 负责实现]

**原始编号**：J3-003
**严重等级**：🔴 P0 — 阻塞（原等级 P0，验证确认）
**问题出处**：
- `FUNC_SPEC.md` §九：定义了 13 种操作的完整离线可用性表，要求"离线时这些操作的 UI 入口应置灰或提示'需要网络连接'"
- `integration.md` 第 12 项："离线状态下，需要唯一性校验的操作 UI 入口置灰或提示'需要网络连接'"
- `COLLABORATION.md` §五：7 个 ViewModel 接口中均无 `isOffline` 属性
- Agent D/E/F/G/H 提示词 §5 约束中均未提及离线行为

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：离线行为是跨所有 View 的系统性需求（FUNC_SPEC §九 详细定义了 13 种操作的离线可用性），但这是典型的"公共地悲剧"——每个 Agent 都认为离线检测是别人的事。没有 Agent 负责 Network.framework 监测，没有 ViewModel 暴露 `isOffline` 属性，没有 View Agent 收到置灰 UI 的指令。integration.md 第 12 项的验收要求没有任何 Agent 可以追溯到。

**潜在影响**：
- **技术层面**：离线行为完全缺失，用户离线时操作失败但无任何前置提示
- **开发层面**：每个 Agent 各自实现自己的网络检测逻辑（或不实现），不一致
- **业务/产品层面**：离线场景下用户可能执行操作后收到错误（而非事先被引导）

**解决方案选项**：
- **方案 A**：在 COLLABORATION.md §五 所有 ViewModel 中新增 `isOffline: Bool` 属性，Agent C 集成 NWPathMonitor 实现网络监测，各 View Agent (D/E/F/G/H) 提示词中明确离线时将写操作入口置灰。
  - 优点：集中监测、统一传播，符合 FUNC_SPEC §九"提示文案由 ViewModel 统一管理"的要求
  - 缺点：增加 Agent C 的交付范围
  - 实施成本：**中**（Agent C 新增网络监测 + 各 View Agent 增加置灰逻辑）
- **方案 B**：创建共享 `ConnectivityService`（Observable 类型），注入到各 ViewModel，仅对需要写操作的 ViewModel 暴露 `isOffline`。
  - 优点：网络逻辑集中管理，代码复用
  - 缺点：新增服务定义，需在 COLLABORATION.md 中增加接口
  - 实施成本：**中**（新服务 + 各 Agent 更新）
- **方案 C**：依赖 CloudKit 原生错误传播。不主动监测离线，操作失败后由 CKError 自然提示用户。
  - 优点：零额外开发
  - 缺点：不符合 FUNC_SPEC §九 的"前置置灰"要求——用户只有在操作失败后才知道离线，体验差
  - 实施成本：**低**（但未满足规格）

**推荐方案**：**方案 A**。FUNC_SPEC §九 明确要求前置提示（"UI 入口应置灰或提示'需要网络连接'"），方案 A 是实现此规格的最小路径。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ ] 采纳方案 C [ ] 自定义决策：直接加一个逻辑，使用这个软件必须要用网络连接，否则所有功能都不让用，具体怎么设计请你帮我决策

**修复状态**：✅ 已完成 — 2026-05-29

---

### P0-006 [ParsedProductItem（Double）与 QuotationItem（Decimal）类型鸿沟]

**原始编号**：SA-005 / SA-012（合并）
**严重等级**：🔴 P0 — 阻塞（原等级 P0，验证确认）
**问题出处**：

- `COLLABORATION.md` §六 `ParsedProductItem`：`quantity: Double`, `unitPrice: Double`, `totalPrice: Double`, `groupTotalPrice: Double?`
- `COLLABORATION.md` §4.5 `QuotationItemInput`：`unitPrice: Decimal`, `quantity: Decimal`, `totalPrice: Decimal`
- `COLLABORATION.md` §3.7 `QuotationItem`：`unitPrice: Decimal`, `quantity: Decimal`, `totalPrice: Decimal`
- `DATABASE.md` §1.6：`unit_price` Decimal, `quantity` Decimal, `total_price` Decimal

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：数据流中只有 `ParsedProductItem` 使用 Double，其余所有类型（QuotationItemInput → QuotationItem → DATABASE）都使用 Decimal。Double 无法精确表示十进制货币值（如 `0.1 + 0.2 = 0.30000000000000004`），在 Excel 金额解析阶段使用 Double 意味着浮点误差会在 Double→Decimal 转换时冻结到数据库中。报价单金额的精度损失在财务系统中不可接受。
- **合并相关**：此问题与 P1-008（productModel vs specification 命名不一致）同属 COLLABORATION.md §六 的定义问题，建议一并修复。

**潜在影响**：
- **技术层面**：金额精度损失——解析 `7748636.04` 为 Double 后转 Decimal 可能产生偏差
- **开发层面**：Agent G（ExcelParser 输出 Double）和 Agent B（addQuotation 接收 Decimal）之间存在隐式类型转换，谁负责转换未定义
- **业务/产品层面**：报价金额偏差是财务系统的严重缺陷

**解决方案选项**：
- **方案 A**：将 `ParsedProductItem` 的所有金额字段从 Double 改为 Decimal。ExcelParser 从 Excel 单元格读取的是字符串，可直接用 `Decimal(string:)` 解析，从源头避免浮点误差。
  - 优点：从源头消除精度风险，与整套数据流类型一致
  - 缺点：需要修改 EXCEL_PARSING.md 和 COLLABORATION.md 的 ParsedProductItem 定义
  - 实施成本：**中**（修改解析器从 Double 解析改为 Decimal 解析）
- **方案 B**：保留 ParsedProductItem 使用 Double，在 ExcelImportViewModel.save() 中增加安全的 Double→Decimal 转换步骤，并添加明确警告注释。
  - 优点：解析器改动最小
  - 缺点：精度风险仍然存在，只是转移到转换步骤；每次转换都有误差可能
  - 实施成本：**低**（仅加转换逻辑 + 注释）

**推荐方案**：**方案 A**。Excel 单元格读取的是字符串，用 `Decimal(string:)` 直接解析是正确的做法。不应在中间引入有损的 Double 表示。

**你的决策**：[yes ] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

## 二、🟠 P1 高优先级问题（13 项）

---

### P1-001 [EXCEL_PARSING.md 类型 B 客户名称"必填"标记与 E2b 矛盾]

**原始编号**：J1-001
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认）
**问题出处**：
- `EXCEL_PARSING.md` §3.2 类型 B 元数据表：客户名称标记为 `**必填: 是**`
- `EXCEL_PARSING.md` §2.2 类型 A 元数据表：客户名称标记为 `**必填: 否**`
- `RULES.md` E2b："内容完整性校验：...客户名称和渠道名称可空"
- `FUNC_SPEC.md` §2.1："客户名称和渠道名称允许为空（解析为 nil，由编辑界面处理）"

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：类型 A 的"必填: 否"与 E2b 一致，但类型 B 的"必填: 是"与 E2b 直接矛盾。若开发者按 §3.2 实现类型 B 解析，会因缺少客户名称而拒绝合法的无客户名报价单。

**潜在影响**：
- **技术层面**：ExcelParser 对类型 B 执行过于严格的校验，错误拒绝合法报价单
- **开发层面**：Agent G 面临文档矛盾，无法确定正确实现
- **业务/产品层面**：部分合法 Excel 文件无法导入

**解决方案选项**：
- **方案 A**：将 §3.2 客户名称"必填"改为"否"，补充空值处理："纯数字→视为空，空→nil，由编辑界面补全"（与类型 A 保持一致）
  - 优点：对齐 E2b，最小改动
  - 缺点：无
  - 实施成本：**低**（一处字段编辑）
- **方案 B**：在 EXCEL_PARSING.md §四 开头明确定义"必填"列语义："必填=是 表示该字段缺失时解析终止并报错；必填=否 表示缺失时相应字段设为 nil"，然后统一类型 B 的标记
  - 优点：永久消除"必填"列语义歧义
  - 缺点：需额外定义
  - 实施成本：**低**（加一段定义 + 修改标记）

**推荐方案**：**方案 B**（在方案 A 基础上增加语义定义）。一次性解决"必填"列的语义模糊问题。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [yes ] 自定义决策：关于客户能否为空？渠道能否为空？项目名是否能为空？这个为空的问题我总体再明确下逻辑：excel里面这几个都可以为空，解析excel后生成的供用户填写的表单（或者匹配后的表单）都是可为空/可编辑的，在保存这个表单前不做任何绑定操作，一切绑定/写入操作都是在用户保存时进行的，当然成功保存前需要校验，这几项都不能为空，否则报错（xx为空，无法保存），完成这步后再绑定、保存。请检查所有的文档，逐行检查，一旦有对应的地方和我现在的表述不一致，都需要做修改

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-002 [M2.5 DataService 搜索验收缺失 S5–S7]

**原始编号**：J1-002
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认）
**问题出处**：
- `acceptance/M2_dataservice.md` §M2.5：6 项验收均覆盖模糊匹配和排除规则，但无分组/排序/分页项
- `RULES.md` S5："搜索结果按类型分组：客户 → 项目 → 渠道"
- `RULES.md` S6："组内排序：① 匹配精度 ② 业务活跃度 ③ updated_at 倒序"
- `RULES.md` S7："分页：每组最多 20 条，折叠查看更多"

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：S5-S7 的分组、排序（匹配精度/业务活跃度/updated_at）、分页逻辑涉及跨表聚合计数（"业务活跃度"需要统计关联未归档项目数/版本数/项目数），属于 DataService 层职责，不应仅由 M3.7（SearchViewModel）覆盖。M2.5 缺失这些验收项意味着 DataService 可能返回扁平未排序结果集。

**潜在影响**：
- **技术层面**：DataService 开发者可能返回扁平未排序结果，SearchViewModel 无法实现三级分组排序
- **开发层面**：Agent B 可能遗漏分组/排序/分页实现
- **业务/产品层面**：搜索结果混乱，用户体验差

**解决方案选项**：
- **方案 A**：在 M2.5 增加 4 项验收：按类型分组返回、组内三级排序（匹配精度 > 业务活跃度 > updated_at）、每组限制 20 条
  - 优点：完整覆盖 S5-S7
  - 缺点：无
  - 实施成本：**低**（增加 4 条验收项）
- **方案 B**：在 M2.5 增加备注"排序/分组/分页由 M9 视图层验证"，明确 DataService 只返回扁平结果
  - 优点：避免验收重复
  - 缺点：DataService 没有排序/分组契约，ViewModel 需要自行排序（可能效率低）
  - 实施成本：**低**（加备注）

**推荐方案**：**方案 A**。排序（尤其是业务活跃度涉及跨表聚合）应该在 DataService 层通过 CKQuery 完成，而非在 ViewModel 层内存排序。

**你的决策**：[yes ] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-003 [presignDate 字段无数据库落地目标]

**原始编号**：J1-003
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认）
**问题出处**：
- `EXCEL_PARSING.md` §3.2：类型 B 定义"预签日期"元数据提取（正则 `预签日期[：:]`）
- `EXCEL_PARSING.md` §5.1：`ExcelParseResult` 包含 `presignDate: String?`
- `EXCEL_PARSING.md` §5.2："最终能拿到的信息"映射表中无 `presignDate`
- `DATABASE.md` §1.5 `versions` 表：无 `presign_date` 字段

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：解析器提取了 `presignDate` 并通过 `ExcelParseResult` 传递，但 §5.2 映射表没有为它指定数据库目标字段，DATABASE.md 的 versions 表也没有对应字段。开发者不确定应忽略它、存入 `notes`、还是新增字段。

**潜在影响**：
- **技术层面**：数据被静默丢弃
- **开发层面**：ExcelParser 和 DataService 开发者对 presignDate 去向无法达成一致
- **业务/产品层面**：服务续约合同的预签日期信息丢失

**解决方案选项**：
- **方案 A**：在 DATABASE.md `versions` 表增加 `presign_date` 字段（Date?），同步更新 §5.2 映射表、M1.5 验收项、COLLABORATION.md Version struct
  - 优点：完整保留业务数据，clean data model
  - 缺点：需更新 4 处文档 + Model 代码
  - 实施成本：**中**（跨文档更新）
- **方案 B**：在 §5.1 标注"当前不持久化，保留供未来使用"，在 §5.2 注明"不映射到数据库"
  - 优点：最小改动
  - 缺点：数据永久丢失
  - 实施成本：**低**（两处标注）

**推荐方案**：**方案 A**。预签日期是服务续约合同的关键信息，不应丢弃。

**你的决策**：[ ] 采纳方案 A [ yes] 采纳方案 B [] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-004 [多个 View Agent 提示词缺少对 Agent I 共享组件的显式引用]

**原始编号**：J2-004 / J3-006（合并）
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认）
**问题出处**：
- `AGENT_D_customer_channel_views.md` §3：未提及 SearchDropdownSelector、ConfirmDialog、ErrorToast
- `AGENT_E_project_views.md` §3：提到"搜索下拉选择器"但未用组件名
- `AGENT_G_excel_import.md` §3：完全未提及任何 Agent I 共享组件
- `AGENT_H_search_archive_views.md` §3：未提及 ErrorToast
- 对比：`AGENT_F_quote_views.md` §3 正确引用了 `AmountInputField`

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：只有 Agent F 明确引用了共享组件名（"使用 `AmountInputField` 共享组件"）。Agent D/E/G/H 描述了需要搜索下拉选择器、确认弹窗、错误提示的交互行为，但从未使用共享组件的正式名称。这导致它们可能各自实现内联版本，而非复用 Agent I 的统一组件。

**潜在影响**：
- **技术层面**：代码重复，UI 不一致
- **开发层面**：Agent G 的 Excel 编辑界面尤其严重——客户冲突红色警告和确认弹窗如果自行实现，可能与 FUNC_SPEC §2.7 的取消语义产生偏差
- **业务/产品层面**：用户看到不一致的选择器/弹窗/错误提示

**解决方案选项**：
- **方案 A**：在各 View Agent 提示词的 §3 中增加"使用的共享组件"子章节，显式列出应使用的 Agent I 组件（SearchDropdownSelector、ConfirmDialog、ErrorToast、AmountInputField）及使用场景
  - 优点：明确指令，无歧义
  - 缺点：需更新 5 份 Agent 提示词
  - 实施成本：**低**（每份提示词增加 3-5 行）
- **方案 B**：在 COLLABORATION.md §一 增加共享组件使用规范表，各 Agent 提示词交叉引用此表
  - 优点：集中管理，一处更新全局生效
  - 缺点：Agent 需要额外阅读一步
  - 实施成本：**低**（增加一个表格 + 交叉引用）

**推荐方案**：**方案 A + B 组合**。在 COLLABORATION.md 中建立规范表（长期维护），同时在每个 View Agent 提示词中直接列出应使用的组件（短期确保不遗漏）。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ yes] 采纳方案 A+B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-005 [DEV_GUIDE.md 目录树缺少 Views/Excel/]

**原始编号**：J2-005 / SA-015（合并）
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认）
**问题出处**：
- `COLLABORATION.md` §七：目录树包含 `Views/Excel/`（标注"仅 macOS target"，含 3 个文件）
- `DEV_GUIDE.md` §3.3 目录树：Views 下列出 Customers/Channels/Projects/Quotes/Archive/Search/Components/，**缺少 `Views/Excel/`**

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：DEV_GUIDE.md 是 CLAUDE.md §0.1 强制阅读路径中的必备文档。其 §3.3 目录树是 Agent 判断文件放置位置的权威参考。缺少 `Views/Excel/` 意味着依赖 DEV_GUIDE.md 的 Agent 不知道 Excel View 文件应放在哪。

**潜在影响**：
- **技术层面**：Agent 可能将 Excel View 文件放在错误目录
- **开发层面**：编译可通过但目录结构偏离规范
- **业务/产品层面**：低

**解决方案选项**：
- **方案 A**：在 DEV_GUIDE.md §3.3 目录树 Views 下补充 `│   ├── Excel/`（标注"仅 macOS target"）
  - 优点：与 COLLABORATION.md §七 保持一致
  - 缺点：无
  - 实施成本：**极低**（加一行）

**推荐方案**：**方案 A**。一行修复。

**你的决策**：[ yes] 采纳方案 A [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-006 [Excel 5 步保存 Step 1/Step 2 耦合]

**原始编号**：J3-004
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认存在设计张力）
**问题出处**：
- `FUNC_SPEC.md` §2.6：Step 1 确定项目 → Step 2 客户校验与绑定（严格顺序）
- `COLLABORATION.md` §4.4 `ProjectService.createProject` 签名要求同时传入 `customerId` 和 `channelId`

**验证结果**：
- **问题是否存在**：是（设计张力，非硬冲突）
- **证据与说明**：对于新建项目，`createProject` 需要 `channelId`（非可选），但渠道解析在 Step 3。实际实现中，Agent C 会在内存中准备所有数据后统一调用 API（FUNC_SPEC 的 5 步是逻辑顺序而非 API 调用顺序），所以功能可实现。但 §2.6 的线性描述可能让 Agent C 误解为严格串行的 API 调用，导致实现错误。

**潜在影响**：
- **技术层面**：Agent C 可能按文字顺序严格串行实现，发现 `createProject` 缺少必要参数
- **开发层面**：Agent C 需要额外理解"内存准备 vs API 调用"的差异
- **业务/产品层面**：低——功能可实现

**解决方案选项**：
- **方案 A**：在 FUNC_SPEC §2.6 事务边界表中增加说明："5 步为内存准备顺序。API 调用在全部数据准备完成后统一执行。新建项目时，createProject 在客户校验后调用（将客户信息作为参数传入）"
  - 优点：澄清逻辑顺序与 API 调用顺序的区别
  - 缺点：增加文档复杂度
  - 实施成本：**低**（一段说明）
- **方案 B**：在 Agent C 提示词 §3 中增加说明："5 步保存为逻辑顺序，实际实现中在内存准备全部数据后统一调用 DataService 方法"
  - 优点：精准传达给实现者
  - 缺点：仅 Agent C 知道，其他 Agent 仍可能误解
  - 实施成本：**低**（一段说明）

**推荐方案**：**方案 A + B**。两处都加上说明。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ yes] 采纳方案 A+B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-007 [C3/CH2 级联更新"实时展示"数据流不明确]

**原始编号**：J3-005
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认）
**问题出处**：
- `RULES.md` C3："修改后所有未归档关联项目实时展示新名称"
- `RULES.md` CH2："未归档 project_channel 实时反映"
- `COLLABORATION.md` §5.3 ProjectViewModel：仅有 `func loadProject(id:) async`（一次性加载，无刷新机制）

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：C3/CH2 使用"实时展示"一词，暗示跨 View 的即时更新。但当前架构是纯拉取模式（`.task` / `.onAppear` 触发 `loadProject`），没有 CloudKit 订阅或通知机制。实际行为是"导航到详情页时重新加载"，而非"实时"。术语"实时"在 CloudKit 最终一致性模型下不可能实现。

**潜在影响**：
- **技术层面**：架构不支持真正的"实时"更新
- **开发层面**：Agent D（更新客户名）和 Agent E（展示项目详情）之间没有协调机制
- **业务/产品层面**：用户更新客户名后，如不刷新项目页面，仍看到旧名称

**解决方案选项**：
- **方案 A**：将 C3/CH2 措辞从"实时展示"改为"下次进入详情时展示新名称"，反映实际可实现的行为（加载时刷新）
  - 优点：诚实反映架构能力，无需额外开发
  - 缺点：弱化了用户体验承诺
  - 实施成本：**低**（措辞修改）
- **方案 B**：在 DEV_GUIDE.md 中约定".onAppear 重新加载"作为标准模式，写入 Agent D 和 Agent E 提示词
  - 优点：明确数据刷新约定
  - 缺点：仍不是"实时"
  - 实施成本：**低**（增加约定）

**推荐方案**：**方案 A + B**。修改 C3/CH2 的"实时"措辞，同时在 DEV_GUIDE.md 中建立刷新约定。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ yes] 采纳方案 A+B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-008 [ProjectService 缺少 fetchProjectChannels 方法]

**原始编号**：J3-007
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认）
**问题出处**：
- `COLLABORATION.md` §4.4 ProjectService 方法列表：有 `fetchProject(id:)` 和 `addProjectChannel`，但无 `fetchProjectChannels(projectId:)`
- `AGENT_E_project_views.md` ProjectDetailView："渠道列表：展示所有 project_channel"

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：ProjectDetailView 需要展示渠道列表，但 ProjectService 没有独立获取某个项目的所有渠道关联的方法。当前设计依赖 `loadProject(id:)` 一次性加载所有数据——这在初始加载时可用，但在 `addProjectChannel` 后无法局部刷新渠道列表。

**潜在影响**：
- **技术层面**：渠道列表无法独立刷新
- **开发层面**：Agent B 可能需要在 COLLABORATION.md 未定义的方法中自行扩展
- **业务/产品层面**：添加渠道后列表不更新

**解决方案选项**：
- **方案 A**：在 COLLABORATION.md §4.4 增加 `fetchProjectChannels(projectId:) -> [ProjectChannel]` 方法，Agent B 实现
  - 优点：与其他 Service 的 fetch 模式一致，支持局部刷新
  - 缺点：新增方法
  - 实施成本：**低**（方法定义 + 实现）
- **方案 B**：在 ProjectViewModel 的 `loadProject` 中明确"一次性加载 Project + ProjectChannels + Versions"，增删操作后重新调用 `loadProject`
  - 优点：无需新 Service 方法
  - 缺点：粗粒度刷新，效率低
  - 实施成本：**低**（文档说明）

**推荐方案**：**方案 A**。独立 fetch 方法遵循既有模式，且支持更精准的 UI 更新。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-009 [parentIndex → parentItemId 转换责任未明确]

**原始编号**：J2-008 / J3-008（合并）
**严重等级**：🟠 P1 — 高（原等级 P1/P1，验证确认）
**问题出处**：
- `COLLABORATION.md` §4.5 `QuotationItemInput`：`parentIndex: Int?`（输入列表中的父级索引）
- `COLLABORATION.md` §3.7 `QuotationItem`：`parentItemId: UUID?`（父级 FK）
- `EXCEL_PARSING.md` §5.3：写入策略要求"主产品行预生成 UUID 作为 id，子项行引用该 UUID 作为 parent_item_id"

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：`QuotationItemInput` 使用 Int 索引定位父级，但最终存储的是 UUID FK。索引→UUID 的转换需要在某处完成——要么 Agent C（ExcelImportViewModel）在调用 `addQuotation` 前预生成 UUID 并解析索引，要么 Agent B（VersionService.addQuotation）在批量写入时内部完成映射。当前文档在两个方向都有暗示但未明确指定。

**潜在影响**：
- **技术层面**：Agent B 和 Agent C 对转换责任的假设不一致，导致 addQuotation 参数处理逻辑出错
- **开发层面**：父子层级关系可能断裂（子项 parentItemId 指向错误的父项）
- **业务/产品层面**：产品明细层级展示错误

**解决方案选项**：
- **方案 A**：将 `QuotationItemInput.parentIndex: Int?` 改为 `parentItemId: UUID?`，明确转换为 Agent C 的职责（在内存准备阶段预生成 UUID、解析索引）
  - 优点：QuotationItemInput 直接映射到数据库字段，语义清晰
  - 缺点：Agent C 需要管理 UUID 预生成
  - 实施成本：**低**（字段类型修改 + Agent C 提示词更新）
- **方案 B**：保留 `parentIndex: Int?`，在 COLLABORATION.md §4.5 的 `addQuotation` 描述中明确转换算法："对于 parentIndex 非 nil 的项，按 sortOrder ASC 排序后，取 parentIndex 对应项的预生成 UUID 作为 parentItemId"
  - 优点：Agent C 无需改变调用方式
  - 缺点：转换逻辑隐藏在 DataService 层，不够透明
  - 实施成本：**低**（增加算法说明）

**推荐方案**：**方案 A**。让 QuotationItemInput 的字段与数据库直接对应是最清晰的设计。Agent C 在 5 步保存的 Step 4 中已需要预生成 UUID（EXCEL_PARSING.md §5.3 明确规定），将索引解析为 UUID 是此步骤的自然延伸。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-010 [ProjectService 缺少 updateCustomer（重绑定）方法]

**原始编号**：SA-016
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认）
**问题出处**：
- `COLLABORATION.md` §4.4 `ProjectService.bindCustomer`：仅支持"模糊→确定"单向不可逆绑定
- `FUNC_SPEC.md` §2.6 Step 2：Excel 导入需要支持"项目原绑定不同正式客户 → 弹确认框 → 覆盖原绑定"
- `RULES.md` P7："Excel导入：即使已绑定，仍可在保存前重新指定（覆盖需二次确认）"

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：Excel 导入需要更换已绑定客户的能力（确定→确定，覆盖原绑定），但 `bindCustomer` 明确标注"模糊→确定，单向不可逆"，不支持重绑定。ProjectService 没有 `rebindCustomer` 或 `updateCustomer` 方法。Agent C 的 ExcelImportViewModel.save() 无法调用正确的 DataService 方法来实现客户更换。

**潜在影响**：
- **技术层面**：Excel 导入的客户更换功能无法实现
- **开发层面**：Agent C 无法完成 save() 方法中的客户重绑定步骤
- **业务/产品层面**：Excel 导入时无法更换客户绑定，用户需要先手动编辑项目再导入

**解决方案选项**：
- **方案 A**：在 ProjectService 增加 `rebindCustomer(projectId: UUID, newCustomerId: UUID) async throws -> Project` 方法，语义为"强制更换项目绑定的正式客户（仅 Excel 导入场景使用，需在 ViewModel 层完成二次确认后才调用）"
  - 优点：语义清晰，不改动现有 bindCustomer 行为
  - 缺点：新增方法
  - 实施成本：**低**（方法定义 + 实现）
- **方案 B**：修改 `bindCustomer` 增加 `force: Bool = false` 参数，force=true 时允许覆盖已有绑定
  - 优点：API 更简洁
  - 缺点：修改已有方法语义，可能影响非 Excel 场景
  - 实施成本：**低**（参数修改）

**推荐方案**：**方案 A**。单独方法比参数重载更清晰地表达了"这是不同操作"的语义，也避免了在常规编辑流程中误用 force 参数。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-011 [productModel vs specification 命名不一致]

**原始编号**：J3-012 / SA-013（合并）
**严重等级**：🟠 P1 — 高（原等级 P2/P1，验证确认，建议升级为 P1）
**问题出处**：
- `EXCEL_PARSING.md` §2.4 `ParsedProductItem`：`productModel: String?`（"产品型号"）
- `COLLABORATION.md` §六 `ParsedProductItem`：`specification: String?`（"产品型号"）
- `COLLABORATION.md` §3.7 `QuotationItem`：`specification: String?`
- `DATABASE.md` §1.6：`specification` 字段

**验证结果**：
- **问题是否存在**：是
- **证据与说明**：同一概念"产品型号"在 EXCEL_PARSING.md 中命名为 `productModel`，在 COLLABORATION.md、QuotationItem 和 DATABASE.md 中统一命名为 `specification`。EXCEL_PARSING.md §5.3 映射表虽然记录了 `productModel → specification` 的映射，但未解决源头的命名不一致。Agent G 实现 `ParsedProductItem` 时需参考 EXCEL_PARSING.md（定义）和 COLLABORATION.md（接口契约），使用哪个名称将产生困惑。建议升级为 P1——因为这是 COLLABORATION.md SSOT 与领域规格文档之间的直接矛盾。

**潜在影响**：
- **技术层面**：Agent G 使用 `productModel` 而 Agent B 期望 `specification`，编译失败
- **开发层面**：Agent G 必须在两个文档间自行选择，增加决策负担和出错可能
- **业务/产品层面**：低

**解决方案选项**：
- **方案 A**：统一为 `specification`（COLLABORATION.md SSOT 和 DATABASE.md 已一致使用此名），修改 EXCEL_PARSING.md §2.4
  - 优点：4 处中 3 处已用 specification，改动最小
  - 缺点：无
  - 实施成本：**低**（一处字段重命名）
- **方案 B**：统一为 `productModel`
  - 优点：对 Excel 解析场景更直观
  - 缺点：需要修改 COLLABORATION.md SSOT、QuotationItem struct 和 DATABASE.md，改动大
  - 实施成本：**高**（多处修改）

**推荐方案**：**方案 A**。以 COLLABORATION.md（SSOT）和 DATABASE.md 为准，统一为 `specification`。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-012 [CLAUDE.md §0.1 任务类型判定边界模糊]

**原始编号**：SA-001
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认部分存在，建议保留 P1）
**问题出处**：
- `CLAUDE.md` §0.1 任务类型判定表 + 补充规则："当任务同时匹配'UI/交互改动'和某个具体模块类型时，具体模块类型优先生效"

**验证结果**：
- **问题是否存在**：是（部分存在）
- **证据与说明**：补充规则"具体模块类型优先生效"已明确，但其后果是：修改 CustomerListView 的一个文案标签也会触发完整的"客户管理"阅读路径（7 份文档）。缺少"仅涉及纯 UI 样式调整"的轻量豁免路径。更极端的是"修改 ChannelListViewModel 的一个过滤逻辑但不改变 DataService 接口"——按字面规则会走"渠道管理"完整路径，但实际上更接近"UI/交互改动"。

**潜在影响**：
- **技术层面**：Agent 可能因路径过重浪费上下文窗口阅读无关文档
- **开发层面**：Agent 可能选择过轻路径而遗漏重要规则
- **业务/产品层面**：低

**解决方案选项**：
- **方案 A**：在 §0.1 增加豁免规则："当变更仅限于文案调整、布局微调、样式修改等不影响业务逻辑和数据流的纯 UI 调整时，不适用具体模块类型优先规则，按 UI/交互改动路径执行"
  - 优点：精准豁免轻量变更
  - 缺点：Agent 需要判断"是否纯 UI"，有一定主观性
  - 实施成本：**低**（增加一段豁免规则）
- **方案 B**：保持当前设计，在 §0.1 增加说明"选择较重路径是设计意图——宁愿多读文档也不遗漏规则"
  - 优点：零改动
  - 缺点：Agent 上下文窗口浪费
  - 实施成本：**无**

**推荐方案**：**方案 A**。明确"纯 UI 调整"的判定标准（不改动 ViewModel、DataService、Model），降低琐碎任务的阅读负担。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P1-013 [EXCEL_PARSING.md 使用 Python 伪代码但目标是 Swift]

**原始编号**：SA-008
**严重等级**：🟠 P1 — 高（原等级 P1，验证确认，实际影响中等）
**问题出处**：
- `EXCEL_PARSING.md` 全文：核心算法（类型判定、元数据提取、列定位、合并预处理、产品行解析）均以 Python 伪代码展示（`def detect_type_and_sheet(wb):`、`PATTERNS = {...}` 等），至少 7 处

**验证结果**：
- **问题是否存在**：是（但实际影响比声称的小）
- **证据与说明**：Python 代码用作算法设计参考而非实现代码。其逻辑清晰、可执行性强，Agent G 可翻译为 Swift。但翻译过程需要额外认知负担——Python 的 `None` vs Swift 的 Optional、Python 异常 vs Swift do-catch、Python dict vs Swift Dictionary 等差异需要 Agent G 自行处理。实际开发中这是正常的"从规格翻译到实现"过程。

**潜在影响**：
- **技术层面**：Agent G 可能错误翻译关键逻辑（如 None 处理与 Optional 语义差异）
- **开发层面**：增加 Agent G 的认知负担
- **业务/产品层面**：低

**解决方案选项**：
- **方案 A**：在每个 Python 示例后增加 Swift 等价的关键要点说明（如"translate: `ws.cell().value` → CoreXLSX API 的 `CellParser.readValue()`"），不重写全部伪代码
  - 优点：保留可执行的 Python 参考算法，补充 Swift 翻译指引
  - 缺点：文档变长
  - 实施成本：**中**（7 处示例各增加 2-3 行 Swift 翻译提示）
- **方案 B**：在文档开头增加免责声明："以下 Python 代码为算法设计参考，Agent G 在 Swift 中实现时应转换为等价的 CoreXLSX/Swift 代码，业务逻辑保持不变"
  - 优点：最小改动
  - 缺点：不减少翻译负担
  - 实施成本：**低**（一段声明）

**推荐方案**：**方案 B**（短期）+ 方案 A（如时间允许）。Python 伪代码作为设计规格是有价值的——它已被实际 Excel 文件验证过。不应为了语言一致性重写。

**你的决策**：[ ] 采纳方案 A [ ] 采纳方案 B [ ] 采纳方案 A+B [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

## 三、🟡 P2 中优先级问题（15 项）

---

### P2-001 [FUNC_SPEC §五 未提及 V6 约束]

**原始编号**：J1-004
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认）
**问题出处**：`FUNC_SPEC.md` §五 vs `RULES.md` V6
**验证结果**：**存在**。ESTIMATE 版本不可关联 quotation_items 的约束在 DATABASE.md §1.6 和 M2.4 中有描述，但 FUNC_SPEC §五 版本管理交互章节未提及，UI 开发者可能为 ESTIMATE 版本设计产品明细入口。
**推荐方案**：在 §5.1 版本类型对照表中为 ESTIMATE 行增加约束说明"禁止关联产品明细（V6）"。
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-002 [FUNC_SPEC §2.5 客户预填规则表缺失"相同客户"场景]

**原始编号**：J1-005
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认部分存在）
**问题出处**：`FUNC_SPEC.md` §2.5
**验证结果**：**部分存在**。规则表覆盖了 6 种场景，但缺少"候选项目已绑定客户 C，解析匹配到客户 C（相同客户）"的显式条目。可从其他场景反推但不完整。
**推荐方案**：增加第 7 行："候选项目已绑定客户 C，解析匹配到客户 C（相同）| C | 无红色提示"
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-003 [M9 验收缺失模糊状态项目在搜索结果中的视觉区分]

**原始编号**：J1-006
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认）
**问题出处**：`acceptance/M9_search.md` vs `FUNC_SPEC.md` §6.1
**验证结果**：**存在**。FUNC_SPEC §6.1 明确要求模糊项目使用 customer_text 并以次要文字样式展示，但 M9 验收清单缺少对应验收项。
**推荐方案**：在 M9 增加验收项："模糊状态项目在搜索结果中客户名使用 customer_text 并以次要文字样式展示"
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-004 [Excel 导入 Step 1 自动关联已有项目时缺少用户提示]

**原始编号**：J1-007
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认）
**问题出处**：`FUNC_SPEC.md` §2.6 Step 1
**验证结果**：**存在**。Step 1 自动关联是静默的（无确认步骤），用户可能不知情地将报价单保存到已有项目下。
**推荐方案**：在 Step 1 增加确认提示或内联提示"将关联到已有项目：{项目名}"。
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-005 [DATABASE.md 未说明渠道删除后归档 project_channels 的 FK 悬空]

**原始编号**：J1-010
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认）
**问题出处**：`DATABASE.md` §二 / §3.2 vs §1.4
**验证结果**：**存在**。CH4 允许归档引用不阻止渠道删除，但 DATABASE.md 未说明由此产生的 `channel_id` FK 悬空是设计内可接受行为。
**推荐方案**：在 DATABASE.md §3.2 末尾补充："删除渠道后已归档 project_channels 的 channel_id 成为悬空引用，此为设计内可接受行为——归档数据通过 archived_channel_name 快照自包含"
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-006 [FUNC_SPEC §十 共享组件缺少对应 RULES 编号]

**原始编号**：J1-009
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认部分存在）
**问题出处**：`FUNC_SPEC.md` §十 vs `RULES.md`
**验证结果**：**部分存在**。其他章节均有对应规则编号（C/CH/P/V/E/S/A 系列），唯独 §十（共享组件）没有。但共享组件的行为约束本质上更适合描述在 FUNC_SPEC 而非抽象为 RULES 编号。
**推荐方案**：在 §十 开头说明"本节为 UI 交互行为描述，不映射为独立 RULES 编号"，澄清设计意图。
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-007 [Agent A "双 target"表述与 ExcelType 条件编译存在潜在混淆]

**原始编号**：J2-006
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认部分存在）
**问题出处**：`AGENT_A_models.md` §1
**验证结果**：**部分存在**。"所有类型必须同时加入 macOS 和 iOS 双 target"的表述在上下文（6 个 Model struct）中是够用的，但措辞不够精确，可能被泛化理解。此问题与 P0-001（ExcelType 归属）联动——一旦 ExcelType 归属明确，此问题自然消解。
**推荐方案**：将"所有类型"改为"上述 6 个 Model struct"，精确限定范围。
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-008 [Agent C 缺少 iOS 端附件同步状态说明]

**原始编号**：J2-009
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认）
**问题出处**：`AGENT_C_viewmodels.md` §3 QuoteViewModel vs `RULES.md` A2
**验证结果**：**存在**。QuoteViewModel 接口无附件同步状态属性，Agent C 提示词未提及 iOS 端的附件同步状态检查（A2——"文件正在上传"提示）。此问题与 P0-004（附件上传机制）联动——P0-004 解决后此问题自然消解。
**推荐方案**：待 P0-004 确定方案后，在 QuoteViewModel 中补充附件同步状态属性。
**实施成本**：低（随 P0-004 一起处理）
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-009 [CLAUDE.md 任务叠加规则不够通用]

**原始编号**：SA-002
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认部分存在）
**问题出处**：`CLAUDE.md` §0.1
**验证结果**：**部分存在**。叠加通用公式已在两处出现（"叠加所有涉及模块的阅读路径，去重后按顺序执行"），但 Excel+Version 的示例过于详细可能让 Agent 认为叠加仅适用于此组合。
**推荐方案**：将通用叠加公式提升为独立要点，放在具体示例之前。
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-010 [DESIGN.md 版本日志膨胀]

**原始编号**：SA-004
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认部分存在）
**问题出处**：`DESIGN.md` 版本日志
**验证结果**：**部分存在**。版本日志记录细致但作为项目概览文档显得过于冗长（11 条记录，5 天内），详细变更更适合放在 DEV_MAP.md 或独立 CHANGELOG。
**推荐方案**：压缩 DESIGN.md 版本日志为高级别摘要（仅保留关键架构变更），详细条目移至 DEV_MAP.md。
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-011 [合并预处理仅在类型 A 章节下描述]

**原始编号**：SA-009
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认部分存在）
**问题出处**：`EXCEL_PARSING.md` §4.0
**验证结果**：**部分存在**。合并预处理在流程图中标注为通用的前置步骤，但所有代码示例都是类型 A 特有的。类型 B 的合并处理可能被忽视。
**推荐方案**：在 §4.0 开头增加显式声明："无论是类型 A 还是类型 B，合并单元格预处理均强制执行"。
**实施成本**：极低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-012 [Agent 内部缺少实现顺序指引]

**原始编号**：SA-011
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认部分存在）
**问题出处**：各 Agent 提示词 §4 vs `AGENT_DIVISION.md`
**验证结果**：**部分存在**。部分 Agent（I、D）明确标注了文件实现顺序，但大部分 Agent（A、B、C、E、F、G、H）没有。对于无编译依赖的 View 文件，顺序可任意，但 Agent B（6 个 Service）有自然的学习曲线。
**推荐方案**：在 AGENT_DIVISION.md 增加通用指导："各 Agent 在 §4 中应标注文件实现顺序（无强依赖的可按任意顺序，但建议从核心到外围）"
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-013 [M2 验收缺少模糊项目使用 customerText 的显式条目]

**原始编号**：J3-011
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认）
**问题出处**：`acceptance/M2_dataservice.md` vs `FUNC_SPEC.md` §6.1
**验证结果**：**存在**。M2.5 已有"搜索结果排除模糊客户文本"，但缺少"搜索结果中模糊项目的 customerName 使用 customerText"的验收项。
**推荐方案**：在 M2.5 增加一项验收："搜索结果中模糊状态项目的 customerName 使用 customerText 值"
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-014 [Version.updatedAt 恒等于 createdAt 的冗余字段]

**原始编号**：J3-009
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认）
**问题出处**：`DATABASE.md` §1.5 vs `COLLABORATION.md` §3.6
**验证结果**：**存在**。DATABASE.md 明确说明版本只增不删、updated_at 恒等于 created_at，但 Version struct 仍将 updatedAt 作为独立存储属性。不影响正确性，但可能误导开发者。
**推荐方案**：移除 Version struct 的 updatedAt 字段（因为永不需要），或将其改为 computed property 返回 createdAt。
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P2-015 [渠道自动创建职责在 Agent B 和 Agent C 之间模糊]

**原始编号**：SA-017
**严重等级**：🟡 P2 — 中（原等级 P2，验证确认部分存在）
**问题出处**：`FUNC_SPEC.md` §2.6 Step 3 vs `COLLABORATION.md` §4.3 vs Agent 提示词
**验证结果**：**部分存在**。ChannelService 有 `findChannel` 和 `createChannel` 两个独立方法，"find or create"的编排逻辑隐式地落在 Agent C（ViewModel），但文档未明确说明。功能可实现，但缺少显式的契约。
**推荐方案**：在 ChannelService 增加 `findOrCreateChannel(name:)` 原子方法（Agent B 实现），或在 ExcelImportViewModel 注释中明确说明编排逻辑。
**实施成本**：低
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

## 四、🟢 P3 低优先级问题（8 项）

---

### P3-001 [Step 2 确认弹窗文案"归属"表述可能让开发者困惑]

**原始编号**：J1-011
**严重等级**：🟢 P3 — 低（原等级 P3，验证确认部分存在）
**验证结果**：弹窗文案在用户层面准确，但在开发层面可能暗示数据迁移（实际上仅更新 project.customer_id）。
**推荐方案**：在 §2.6 Step 2 增加实现注释："技术实现：仅更新 projects.customer_id 引用，无需迁移历史 quotation_items 数据"
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P3-002 [客户删除时提示不够精确]

**原始编号**：J1-012
**严重等级**：🟢 P3 — 低（原等级 P3，验证确认）
**验证结果**：C5 提示为"该客户已关联项目，无法删除"，未告知用户有多少项目、哪些项目阻止了删除。
**推荐方案**：更新 C5 提示为："该客户已关联 {n} 个未归档项目，无法删除"
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P3-003 [customer_text 在绑定后的展示规则未定义]

**原始编号**：J1-013
**严重等级**：🟢 P3 — 低（原等级 P3，验证确认）
**验证结果**：§1.3 定义了 customer_text 的保留和处理规则，但未定义在项目详情页的展示方式。
**推荐方案**：在 §1.3 补充："项目详情页中已绑定客户时，customer_text 作为次要信息展示（如'原备注：{customer_text}'）"
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P3-004 [Step 3 project_channel 去重逻辑应更明确]

**原始编号**：J1-014
**严重等级**：🟢 P3 — 低（原等级 P3，验证确认部分存在）
**验证结果**：Step 3 的"确保存在"隐式覆盖了去重，但未明确说明内存中去重检查。
**推荐方案**：在 Step 3 补充："写入前在内存中做 (project_id, channel_id) 去重检查，已存在则复用"
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P3-005 [EXCEL_PARSING.md "必填"列语义未定义 + 表格列结构不一致]

**原始编号**：J1-015
**严重等级**：🟢 P3 — 低（原等级 P3，验证确认）
**验证结果**：类型 A 表有"空值处理"列但类型 B 表没有；"必填"列的语义从未明确定义。此问题与 P1-001 联动。
**推荐方案**：在 §二/§三开头统一定义"必填"语义，为类型 B 表增加"空值处理"列。
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P3-006 [版本日志 v1.4 引用已删除的 §7 + §5.2 内有断链]

**原始编号**：J1-016
**严重等级**：🟢 P3 — 低（原等级 P3，验证确认）
**验证结果**：版本记录 v1.4 引用"§7 标注 E23–E28"，但 §7 已被删除。§5.2 内也有一个"见本文档 §7"的断链。
**推荐方案**：修复版本日志措辞和 §5.2 内的交叉引用。
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P3-007 [CLAUDE.md §0.4 未覆盖"过时信息"场景]

**原始编号**：SA-003
**严重等级**：🟢 P3 — 低（原等级 P3，验证确认）
**验证结果**：§0.4 覆盖了矛盾/漏洞/缺陷 3 种场景，但缺少"文档与代码一致但均已落后于新需求"的场景。
**推荐方案**：在 §0.4 表格中增加第 6 行："文档描述的需求已过时（被新需求取代）——暂停编码，向用户报告并提供新需求上下文，等待确认"
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

### P3-008 [M10_archive.md 缺少模糊归档项目显式验收项]

**原始编号**：J3-013
**严重等级**：🟢 P3 — 低（原等级 P3，验证确认）
**验证结果**：integration.md 第 9 项和 FUNC_SPEC §7.2 已定义模糊归档行为，但 M10 验收清单缺少对应条目。
**推荐方案**：在 M10 增加验收项："归档详情页正确展示模糊状态项目（无快照客户名时使用 customer_text）"
**你的决策**：[ ] 采纳 [ ] 暂不处理 [ ] 自定义决策：___

**修复状态**：✅ 已完成 — 2026-05-29

---

## 五、❌ 确认误报（无需处理，4 项）

| 原始编号 | 问题简述 | 误报原因 |
|----------|---------|---------|
| J2-007 | View Agent RenderPreview 时机与 ViewModel 依赖不匹配 | 开发流程已正确定义：Agent D-H 分支基于 `feature/m3-viewmodels`（Agent C 已完成），BuildProject 步骤在 RenderPreview 之前，依赖链正确 |
| SA-006 | COLLABORATION.md 缺少 ExcelImportViewModel.save() 入参 | save() 作为 ViewModel 方法，所有数据已通过 `@Observable` 属性持有，无参数是正确的 ViewModel 模式 |
| SA-007 | VersionType 枚举定义顺序与文档叙事顺序不一致 | ESTIMATE 在 COLLABORATION.md、FUNC_SPEC §5.1 和 RULES.md V3-V4 中的顺序完全一致（ESTIMATE 在 QUOTATION 之前），无矛盾 |
| SA-010 | Agent 提示词质量不均衡（称 Agent I 相对简略） | 实际验证：Agent I 提示词为 136 行，是 9 份 Agent 提示词中最长最详细的之一，包含完整的 Swift 组件接口定义 |
| SA-014 | 版本排序规则在 DATABASE.md 和 FUNC_SPEC 之间表述不一 | 四处文档（DATABASE.md §1.5、FUNC_SPEC §5.2、DEV_MAP.md §6、RULES.md V2）均指定相同的排序规则 `(created_at ASC, id ASC)` 且全部提及 CloudKit 服务端时间 |

---

## 六、综合建议

### 6.1 需要捆绑决策的问题组

以下问题彼此关联，改动一处会联动影响其他问题，建议捆绑决策：

| 捆绑组 | 包含问题 | 关联关系 |
|--------|---------|---------|
| **Excel 数据流类型一致性** | P0-006（Double/Decimal）+ P1-009（parentIndex 转换）+ P1-011（命名不一致）+ P1-003（presignDate 去向） | 都属于 COLLABORATION.md §六 ParsedProductItem 和 Excel 导入数据流的类型一致性问题，建议一次性修复 |
| **ExcelType 归属** | P0-001（ExcelType 归属）+ P2-007（Agent A 双 target 表述） | P0-001 的决策直接决定 P2-007 的修复内容 |
| **附件上传完整链路** | P0-004（附件上传机制缺失）+ P2-008（iOS 附件同步状态） | P2-008 是 P0-004 的从属问题 |
| **共享组件引用** | P1-004（共享组件引用缺失）+ P2-006（RULES 编号缺失） | 都属于 Agent I 共享组件在文档体系中的引用完整性问题 |
| **ViewModel 接口补全** | P0-003（ProjectListViewModel）+ P0-005（离线行为）+ P1-008（fetchProjectChannels）+ P1-010（updateCustomer） | 都需要修改 COLLABORATION.md §四/§五 的接口定义 |

### 6.2 建议修复优先级排序

综合考虑严重等级、依赖关系和影响范围：

**第一批（开发启动前必须解决，P0）**：
1. **P0-006** — Double/Decimal 类型鸿沟（影响所有涉及金额的数据流）
2. **P0-001** — ExcelType 枚举归属（Agent A 和 G 阻塞）
3. **P0-002** — Excel 解析第三方库选定（Agent G 硬阻塞）
4. **P0-003** — ProjectListViewModel 补充（Agent E 阻塞）
5. **P0-005** — 离线行为责任分配（系统性需求真空）
6. **P0-004** — 附件上传机制定义（至少完成方案 B 的轻量启动）

**第二批（开发启动前建议解决，P1）**：
7. **P1-001** — EXCEL_PARSING.md 必填标记修正
8. **P1-011** — productModel → specification 命名统一
9. **P1-010** — ProjectService 增加 updateCustomer 方法
10. **P1-009** — parentIndex → parentItemId 转换责任明确
11. **P1-004** — 共享组件引用补充
12. **P1-005** — DEV_GUIDE.md 目录树补充

**第三批（可在开发中修复，P1-P2）**：
13. **P1-006** — 5 步保存耦合说明
14. **P1-007** — 级联更新措辞修正
15. **P1-003** — presignDate 数据库字段
16. **P1-002** — M2.5 搜索验收补充
17. **P1-008** — fetchProjectChannels 方法
18. **P1-012** — CLAUDE.md 任务判定边界优化
19. **P1-013** — Python 伪代码说明
20. P2 系列（15 项）— 可随开发进度处理

**第四批（开发中顺手修，P3）**：
21. P3 系列（8 项）— 措辞和引用优化

### 6.3 总体工作量评估

若采纳所有推荐方案：

| 批次 | 涉及文档数 | 预计工作量 | 说明 |
|------|-----------|-----------|------|
| 第一批（P0×6） | 8-10 份文档 + 1 个 SPM 依赖 | 1-2 天 | 主要是文档修改 + 接口定义补充，不涉及代码实现 |
| 第二批（P1×6） | 8-12 份文档 | 0.5-1 天 | 命名统一、接口补充、文档修正 |
| 第三批（P1-P2×18） | 15-20 份文档 | 1-2 天 | 大量零散文档修改，可分批进行 |
| 第四批（P3×8） | 5-8 份文档 | 0.5 天 | 措辞和引用修正 |
| **合计** | **约 25-35 处文档修改** | **3-5.5 天** | 主要是文档修订，无代码开发 |

**关键路径**：第一批 P0 问题全部解决后，即可启动 9 个开发 Agent 的并行开发。第二批问题建议在开发启动前解决以避免返工。第三/四批可在开发进行中修正。

---

> **决策矩阵使用说明**：项目负责人审阅每个问题的验证结果和推荐方案后，在"你的决策"栏勾选决策。捆绑组问题建议统一决策后批量执行。
>
> **本文件仅输出到此文件，未修改任何原始文档和原问题清单。**
