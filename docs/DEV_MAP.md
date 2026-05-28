# QuoteLog 开发详情表

> **维护规则**：见 `../CLAUDE.md` 第 7 节。
> 每完成一批有意义的改动（新文件、新路由、核心函数、重要组件），同步更新本表，避免与实现脱节。

**最后更新**：2026-05-28 — 第八轮文档交叉校验 + 新增 CLAUDE.md §0.4 编码中文档修改强制约束，详见变更日志。

---

## 1. 仓库目录结构（树状概要）

```
QuoteLog/
├── QuoteLog/                    # Swift 源码
│   ├── Models/                  # 6 个 model struct + CKRecord 互转
│   │   ├── Account.swift
│   │   ├── Channel.swift
│   │   ├── Project.swift
│   │   ├── ProjectChannel.swift
│   │   ├── Version.swift
│   │   └── QuotationItem.swift
│   ├── DataService/             # Actor 主入口 + 各实体 CRUD + 搜索
│   │   ├── DataService.swift
│   │   ├── AccountService.swift
│   │   ├── ChannelService.swift
│   │   ├── ProjectService.swift
│   │   ├── VersionService.swift
│   │   └── SearchService.swift
│   ├── ViewModels/              # @Observable 状态管理
│   │   ├── CustomerListViewModel.swift
│   │   ├── ChannelListViewModel.swift
│   │   ├── ProjectViewModel.swift
│   │   ├── QuoteViewModel.swift
│   │   ├── ExcelImportViewModel.swift   # 仅 macOS
│   │   ├── SearchViewModel.swift
│   │   └── ArchiveViewModel.swift
│   ├── Views/
│   │   ├── Customers/
│   │   ├── Channels/
│   │   ├── Projects/
│   │   ├── Quotes/
│   │   ├── Archive/
│   │   ├── Search/
│   │   └── Components/
│   ├── ExcelParser/             # 仅 macOS
│   │   ├── ExcelParser.swift     # A/B 类型判定、合并展开、正则提取、层级恢复
│   │   └── ExcelFormatTypes.swift # 格式类型定义与列映射
│   ├── Extensions/
│   ├── Resources/
│   ├── QuoteLogApp.swift        # App 入口
│   └── ContentView.swift        # 根视图
├── docs/                        # 项目文档
│   ├── DESIGN.md                # 项目总览与文档索引
│   ├── DATABASE.md              # 表结构与 CloudKit 映射
│   ├── FUNC_SPEC.md             # 功能约束与交互行为
│   ├── RULES.md                 # 业务规则编号全集（C1–A3）
│   ├── DEV_GUIDE.md             # 多 Agent 开发指南
│   ├── EXCEL_PARSING.md         # Excel 报价单解析设计
│   ├── EXCEL_TEST_LOG.md        # Excel 解析测试验证日志（Agent 日常开发不需要读）
│   ├── COLLABORATION.md          # 多 Agent 协同开发约束（核心接口定义、命名规范、目录结构）
│   ├── DEV_MAP.md               # 本文件 — 开发详情表
│   ├── agents/                   # Agent 分工与开发提示词
│   │   ├── AGENT_DIVISION.md     # Agent 分工总览（9 个 Agent 职责与依赖）
│   │   ├── AGENT_A_models.md     # Agent A 提示词 — Models 层 (M1)
│   │   ├── AGENT_B_dataservice.md    # Agent B 提示词 — DataService 层 (M2)
│   │   ├── AGENT_C_viewmodels.md     # Agent C 提示词 — ViewModels 层 (M3)
│   │   ├── AGENT_D_customer_channel_views.md  # Agent D 提示词 — 客户与渠道视图 (M4+M5)
│   │   ├── AGENT_E_project_views.md           # Agent E 提示词 — 项目管理视图 (M6)
│   │   ├── AGENT_F_quote_views.md             # Agent F 提示词 — 报价与版本视图 (M7)
│   │   ├── AGENT_G_excel_import.md            # Agent G 提示词 — Excel 导入 (M8, 仅 macOS)
│   │   ├── AGENT_H_search_archive_views.md    # Agent H 提示词 — 搜索与归档视图 (M9+M10)
│   │   ├── AGENT_I_shared_components.md       # Agent I 提示词 — 共享组件 (M11)
│   │   ├── AGENT_J1_functional_review.md      # Agent J1 提示词 — 功能完整性审查
│   │   ├── AGENT_J2_collaboration_review.md   # Agent J2 提示词 — 多Agent协作部署审查
│   │   ├── AGENT_J3_cross_review.md           # Agent J3 提示词 — 功能与分工交叉审查
│   │   └── PRE_DEV_REVIEW_MINUTES.md          # 开发前架构审查会议纪要（J1/J2/J3 统一输出）
│   └── acceptance/              # 功能验收清单（按模块拆分）
│       ├── M1_models.md
│       ├── M2_dataservice.md
│       ├── M3_viewmodels.md
│       ├── M4_customers.md
│       ├── M5_channels.md
│       ├── M6_projects.md
│       ├── M7_quotes.md
│       ├── M8_excel_import.md
│       ├── M9_search.md
│       ├── M10_archive.md
│       ├── M11_shared_components.md
│       └── integration.md
└── CLAUDE.md                    # Agent 行为规范（项目根目录）
```

---

## 2. 模块 / 文件职责表

| 路径 | 职责 | 依赖 |
|------|------|------|
| `Models/Account.swift` | 正式客户 struct，`CKRecord` 互转 | CloudKit |
| `Models/Channel.swift` | 渠道 struct，`CKRecord` 互转 | CloudKit |
| `Models/Project.swift` | 项目 struct（含归档字段），`CKRecord` 互转 | CloudKit |
| `Models/ProjectChannel.swift` | 项目-渠道关联 struct，`CKRecord` 互转 | CloudKit |
| `Models/Version.swift` | 版本 struct（ESTIMATE/QUOTATION），`CKRecord` 互转 | CloudKit |
| `Models/QuotationItem.swift` | 精确报价明细 struct，`CKRecord` 互转 | CloudKit |
| `DataService/DataService.swift` | Actor 主入口，数据库初始化 | Models, CloudKit |
| `DataService/AccountService.swift` | 客户 CRUD + 唯一性校验 | Models, CloudKit |
| `DataService/ChannelService.swift` | 渠道 CRUD + 唯一性校验 | Models, CloudKit |
| `DataService/ProjectService.swift` | 项目 CRUD + 归档逻辑 | Models, CloudKit |
| `DataService/VersionService.swift` | 版本只增不删 + 排序 | Models, CloudKit |
| `DataService/SearchService.swift` | 全局搜索 + 三级排序 | Models, CloudKit |
| `ViewModels/CustomerListViewModel.swift` | 客户列表状态、创建/编辑/删除逻辑 | DataService |
| `ViewModels/ChannelListViewModel.swift` | 渠道列表状态、创建/编辑/删除逻辑 | DataService |
| `ViewModels/ProjectListViewModel.swift` | 项目列表状态、按归档/客户过滤 | DataService |
| `ViewModels/ProjectViewModel.swift` | 项目详情、编辑、归档状态 | DataService |
| `ViewModels/QuoteViewModel.swift` | 版本列表、模糊报价追加、精确报价查看 | DataService |
| `ViewModels/ExcelImportViewModel.swift` | Excel 拖入→解析→编辑→保存全流程（仅 macOS） | DataService, ExcelParser |
| `ViewModels/SearchViewModel.swift` | 全局搜索、分组结果、归档搜索 | DataService |
| `ViewModels/ArchiveViewModel.swift` | 归档项目列表、搜索 | DataService |
| `ExcelParser/ExcelParser.swift` | .xlsx 解析引擎（仅 macOS）：合并展开、A/B 类型判定、正则元数据提取、产品层级恢复。格式定义见 `docs/EXCEL_PARSING.md` | — |
| `ExcelParser/ExcelFormatTypes.swift` | 格式类型定义、列映射枚举（仅 macOS） | — |
| `Views/Customers/` | 客户列表、创建/编辑表单 | ViewModels |
| `Views/Channels/` | 渠道列表、创建/编辑表单 | ViewModels |
| `Views/Projects/` | 项目创建、编辑、详情、归档确认 | ViewModels |
| `Views/Quotes/` | 版本列表、模糊报价追加、精确报价查看/下载 | ViewModels |
| `Views/Search/` | 全局搜索框、分组结果展示 | ViewModels |
| `Views/Archive/` | 归档项目浏览、搜索 | ViewModels |
| `Views/Components/` | 共享 UI 组件（搜索下拉选择器、金额输入框、确认弹窗等） | — |

---

## 3. Models 层索引

| Record Type | struct | 文件 | 关键字段 |
|-------------|--------|------|----------|
| `Account` | `Account` | `Models/Account.swift` | `full_name`, `short_name`（均唯一） |
| `Channel` | `Channel` | `Models/Channel.swift` | `name`（唯一） |
| `Project` | `Project` | `Models/Project.swift` | `name`（仅未归档全局唯一）, `customer_text`, `customer_id`, `is_archived`, 快照字段 |
| `ProjectChannel` | `ProjectChannel` | `Models/ProjectChannel.swift` | `project_id`, `channel_id`（组合唯一） |
| `Version` | `Version` | `Models/Version.swift` | `type`（ESTIMATE/QUOTATION）, `total_amount`（Decimal）, `quotation_number`, `quotation_date`, `notes`, `attachment_path` |
| `QuotationItem` | `QuotationItem` | `Models/QuotationItem.swift` | `parent_item_id`（层级自引用）、`product_name`（子项NULL）、`specification`（产品型号）、`description`（产品说明）、`unit`、`unit_price`、`quantity`、`total_price`（取自 Excel）、`group_total_price`（产品组总价）、`remark`、`sort_order`、`created_at` |

> **时间戳说明**：所有 Model 的 `created_at` / `updated_at` 均取自 `CKRecord.creationDate` / `CKRecord.modificationDate` 系统字段，由 CloudKit 服务端自动维护。`init(record:)` 中读取，`toRecord()` 中不写入。

---

## 4. DataService 方法索引

| Actor | 方法 | 功能 | 关键约束 |
|-------|------|------|----------|
| `AccountService` | `createAccount(fullName:shortName:)` | 创建客户 | 全称/简称唯一性校验（忽略大小写+去空格），重名→"客户已存在" |
| `AccountService` | `updateAccount(id:fullName:shortName:)` | 编辑客户 | 保持唯一性，级联更新未归档项目展示 |
| `AccountService` | `deleteAccount(id:)` | 删除客户 | 检查未归档项目引用，有引用→禁止删除 |
| `AccountService` | `fetchAccounts(search:)` | 查询客户列表 | 模糊匹配 full_name/short_name |
| `AccountService` | `fetchAccount(id:)` | 查询单个客户 | 按 id 查找 |
| `ChannelService` | `createChannel(name:)` | 创建渠道 | 名称唯一性校验，重名→"渠道已存在" |
| `ChannelService` | `updateChannel(id:name:)` | 编辑渠道 | 保持唯一性，级联更新未归档 project_channel |
| `ChannelService` | `deleteChannel(id:)` | 删除渠道 | 检查未归档 project_channels 引用 |
| `ChannelService` | `fetchChannels(search:)` | 查询渠道列表 | 模糊匹配 name |
| `ChannelService` | `fetchChannel(id:)` | 查询单个渠道 | 按 id 查找 |
| `ProjectService` | `createProject(...)` | 创建项目 | 项目名仅未归档全局唯一；渠道必填 |
| `ProjectService` | `updateProject(...)` | 编辑项目 | 项目名唯一；客户绑定后只读 |
| `ProjectService` | `addProjectChannel(projectId:channelId:)` | 新增项目-渠道关联 | 向项目追加新渠道关联；不提供删除关联方法（P5：保留报价历史痕迹） |
| `ProjectService` | `archiveProject(id:)` | 归档项目 | 写快照字段，`is_archived=true` |
| `ProjectService` | `fetchProject(id:)` | 查询单个项目 | 含关联 client/channel 信息 |
| `ProjectService` | `fetchProjects(filter:)` | 查询项目列表 | 支持按归档状态/客户等过滤 |
| `VersionService` | `addEstimate(projectChannelId:amount:notes:)` | 追加模糊报价 | 只增不删，两端可用 |
| `VersionService` | `addQuotation(...)` | 创建精确报价 | 仅 macOS，含 quotation_items（主产品/子项层级）+ 附件 + 报价单号/日期 |
| `VersionService` | `fetchVersions(projectChannelId:)` | 查询版本列表 | 排序 `(created_at ASC, id ASC)` |
| `VersionService` | `fetchQuotationItems(versionId:)` | 查询精确报价明细 | 含主产品/子项层级，按 sort_order 排序 |
| `SearchService` | `search(query:)` | 全局搜索 | 模糊匹配，三级排序分组，仅未归档 |
| `SearchService` | `searchArchive(query:)` | 归档项目搜索 | 仅按项目名匹配，独立于全局搜索 |

---

## 5. ViewModel ↔ View 映射

| ViewModel | 对应 View | 模块 |
|-----------|-----------|------|
| `CustomerListViewModel` | `CustomerListView`, `CustomerEditView` | M4 |
| `ChannelListViewModel` | `ChannelListView`, `ChannelEditView` | M5 |
| `ProjectListViewModel` | `ProjectListView` | M6 |
| `ProjectViewModel` | `ProjectDetailView`, `ProjectEditView`, `ProjectCreateView` | M6 |
| `QuoteViewModel` | `VersionListView`, `EstimateAddView`, `QuotationDetailView` | M7 |
| `ExcelImportViewModel` | `ExcelImportView`（仅 macOS） | M8 |
| `SearchViewModel` | `SearchView`, `SearchResultView` | M9 |
| `ArchiveViewModel` | `ArchiveListView`, `ArchiveDetailView` | M10 |

---

## 6. 关键算法 / 代码段索引

| 主题 | 预计位置 | 说明 |
|------|----------|------|
| 客户/渠道唯一性校验 | `DataService/AccountService.swift`, `ChannelService.swift` | 客户端忽略大小写+去空格比较 |
| 项目名全局唯一校验 | `DataService/ProjectService.swift` | 仅未归档项目 |
| 项目客户状态流转 | `ViewModels/ProjectViewModel.swift`, `ViewModels/ExcelImportViewModel.swift` | 模糊→确定不可逆（常规）；Excel 可覆盖但需确认 |
| Excel 解析与格式校验 | `ExcelParser/ExcelParser.swift` | 仅 macOS |
| Excel 导入 5 步保存 | `ViewModels/ExcelImportViewModel.swift` | 项目→客户→渠道→版本→返回 |
| 搜索结果三级排序 | `DataService/SearchService.swift` | 精度 > 活跃度 > updated_at |
| 归档快照写入 | `DataService/ProjectService.swift` | 归档时冗余客户名/渠道名 |
| 版本列表排序 | `DataService/VersionService.swift` | `(created_at ASC, id ASC)`，CloudKit 服务端时间 |

---

## 7. 核心业务规则索引

> 以下规则编号来自 `docs/RULES.md`。开发和维护时按编号快速定位。

| 领域 | 编号范围 | DEV_MAP 关键文件 |
|------|----------|-----------------|
| 客户管理 | C1–C6 | `AccountService.swift`, `CustomerListViewModel.swift`, `CustomerEditView.swift` |
| 渠道管理 | CH1–CH5 | `ChannelService.swift`, `ChannelListViewModel.swift`, `ChannelEditView.swift` |
| 项目管理 | P1–P9 | `ProjectService.swift`, `ProjectViewModel.swift`, `ProjectDetailView.swift` |
| 版本管理 | V1–V6 | `VersionService.swift`, `QuoteViewModel.swift`, `VersionListView.swift` |
| Excel 导入 | E1–E31 | `ExcelParser.swift`, `ExcelImportViewModel.swift`, `ExcelImportView.swift`；格式定义见 `docs/EXCEL_PARSING.md` |
| 搜索 | S1–S8 | `SearchService.swift`, `SearchViewModel.swift`, `SearchView.swift` |
| 附件同步 | A1–A3 | `VersionService.swift`, `QuotationDetailView.swift` |

---

## 8. 变更日志

| 日期 | 变更摘要 |
|------|----------|
| 2026-05-29 18:00 | P2 基础设施修复（8 项）：Gap1 全部 9 份 Agent 提示词 §3 新增 SSOT 层级声明（防止影子 SSOT 漂移）；Gap2 创建 `docs/SETUP.md` 开发环境搭建指南（Xcode/CloudKit/SPM/分支策略）；Gap3 CLAUDE.md §0.2 新增验收清单签核机制（Agent 完工后将 `- [ ]` 改为 `- [x]` 并追加校验记录）；Gap4 COLLABORATION.md 新增 §十二 变更记录表；Gap5 AGENT_G 提示词 RenderPreview 术语统一（"Xcode SwiftUI Preview"→`RenderPreview`）；NEW-XRAY-02 Agent C 阅读清单新增 M4-M11 全部验收文件；CRT-Y08 Agent I 新增并行风险提示（隐式接口依赖与变更协调）；CRT-Y15 AGENT_DIVISION.md 新增 §六 跨 Agent 问题上报协议（格式+流程+责任边界）。 |
| 2026-05-29 | 五 Agent 独立审查后全量文档修复（5 Blocker + 13 Critical + 10 Suggestion）。Blocker：J1/J2/J3 审查输出文件拆分为独立文件（REVIEW_J1_FUNCTIONAL.md/REVIEW_J2_COLLABORATION.md/REVIEW_J3_CROSS.md）消除竞态条件；DATABASE/COLLABORATION/AGENT_B 三处补全 CKModifyRecordsOperation.isAtomic=true + CloudKit 操作限制 + 重试策略；RULES A1-A2 标注"延后至 v2.0"并移除 M7 附件同步验收项；COLLABORATION §3.9 和 AGENT_A 补 Version.updatedAt 计算属性例外；AGENT_G 增加 CoreXLSX SPM 依赖添加步骤。Critical：COLLABORATION §4.5 QuotationItemInput 增加 id 字段+createdAt 说明、§4.3 findOrCreateChannel 术语修正、§6 ExcelParseResult 同步 EXCEL_PARSING 字段（presignDate/serviceItems）、§8.4 新增 CKError 用户消息映射表、§11 治理冲突澄清；CLAUDE §0.1 新增 ViewModel 全层开发任务类型、§0.4 交叉审核流程改为检查清单；M2 验收补全 fetchProjectChannels/rebindCustomer；FUNC_SPEC §九 新增 NWPathMonitor 实现说明；AGENT_DIVISION §五 输出文件更新+审查通过标准；Agent D/E/F/G/H 提示词增加离线行为约束；Agent F 附件状态标注延后。Suggestion：DEV_GUIDE 新增 BuildProject/RenderPreview 定义；M1 验收补全时间戳来源验证（M1.1-M1.4）；DATABASE §4 补充可选字段 nil 更新语义、§3.1 补充占位 Date 约定。 |
| 2026-05-28 21:30 | 新增 3 个架构审查 Agent（J1/J2/J3）提示词和审查会议纪要模板。J1 审查功能完整性（18 文档），J2 审查多 Agent 协作部署（15 文档），J3 交叉审查功能与分工（9 步交叉比对）。所有审查发现统一输出到 `docs/agents/PRE_DEV_REVIEW_MINUTES.md`。AGENT_DIVISION.md 新增 §五 审查 Agent 章节。DEV_MAP 目录树同步更新。 |
| 2026-05-28 21:00 | 新增多 Agent 协同开发体系：创建 `docs/COLLABORATION.md`（协同开发约束文档，含共享类型定义、DataService 方法签名、ViewModel 接口、命名规范、目录结构、错误处理约定）；创建 `docs/agents/` 目录，含 AGENT_DIVISION.md（9 个 Agent 分工与依赖图）和 9 份独立 Agent 开发提示词（AGENT_A 到 AGENT_I）。DEV_MAP 目录树同步更新。 |
| 2026-05-28 20:00 | 新增 CLAUDE.md §0.4 编码中文档修改强制约束：编码中发现文档逻辑漏洞/矛盾/设计缺陷时，Agent 必须暂停并等待用户确认，禁止擅自修改已有逻辑；新增文档修改后强制交叉审核流程（定位影响范围→统一修改→一致性核对→更新 DEV_MAP）。§0 工作流由三项扩展为四项。 |
| 2026-05-28 19:00 | 第八轮文档交叉校验：FUNC_SPEC §十 子章节编号修正（11.x→10.x，与主章节号对齐）；EXCEL_PARSING.md 重复 v1.3 版本号修正（第三轮交叉审计修复→v1.4）；DESIGN 版本日志重排序（v2.6 提前至 v2.5 之前）；M2 验收补全独立 `addProjectChannel` 校验项；M8 验收补全空产品明细边缘情况；DEV_GUIDE §6 禁止事项 #10 措辞澄清（`#available` vs `#if os` 概念区分）。 |
| 2026-05-28 18:00 | 客户/渠道/项目名为空逻辑统一审计：新增 Excel 保存时客户空字段校验（E31，"客户为空，无法保存"）；FUNC_SPEC §2.6 Step 2 补全客户空校验+事务失败行、§2.5 渠道行补"保存时不可为空"、§3.1 客户改为必填；RULES.md P2 消除歧义（"可选"→"必须"）、E2 范围更新 E1–E30→E1–E31；M2/M6/M8 验收清单同步补全客户必填/空校验项；DESIGN/DEV_MAP E1-E30→E1-E31。 |
| 2026-05-28 17:00 | 第七轮文档全面审计与修复（23 项）：CLAUDE.md 补全 §5.4 核心约束速查、新增"通用代码改动"任务类型、Bug修复/测试代码路径补全、文档矛盾处理规则、阅读/校验验证机制；DESIGN 移除硬编码任务类型数量；DATABASE/RULES/FUNC_SPEC 全面放松归档项目名唯一性约束（归档释放命名空间，新项目可复用）；FUNC_SPEC §2.6 新增 Excel 导入项目名/渠道为空→保存报错校验（E29/E30）、§十一重编号为 §十；M6/M7/M8 验收清单同步更新；EXCEL_PARSING 修复重复 v1.2 版本号。 |
| 2026-05-28 16:00 | 文档体系拆分优化（第二批）：EXCEL_PARSING.md 测试验证数据（§8-§9）剥离至 `docs/EXCEL_TEST_LOG.md`，核心规格从 875 行缩减至 ~590 行。DEV_MAP 目录树同步更新。 |
| 2026-05-28 15:00 | 文档体系拆分优化（第一批）：ACCEPTANCE.md 拆分为按模块的 12 个验收文件（`docs/acceptance/`）；FUNC_SPEC 附录提取为独立 `docs/RULES.md`；CLAUDE.md 精简（删除冗余自检清单、§5.4 缩为指针、同步更新所有阅读路径引用）；DESIGN/DEV_GUIDE/DEV_MAP 同步更新交叉引用和目录树。 |
| 2026-05-28 12:00 | 文档精简：CLAUDE §5.1 表改指针、FUNC_SPEC 删 §10、ACCEPTANCE 删 11 处关联文档脚注、EXCEL_PARSING 删 §7。同步更新所有交叉引用。 |
| 2026-05-28 11:00 | 第五轮文档交叉审计修复（19 项）：P0 EXCEL_PARSING 流程图项目名校验移除、写入策略修正；P1 CLAUDE 自检清单补全 6 项缺口、Excel 路径叠加 V/M7、ACCEPTANCE M8 补 E7/E22、错误文案统一、DEV_MAP 补 addProjectChannel；P2 全栈新功能消除循环引用、跨模块措辞修正、搜索/归档路径加 DATABASE、E26-E28 子章节补全、零产品明细定义、离线提示策略、新增 V6 规则；P3 FUNC_SPEC 新增 §11 共享组件规范、P9 补不可恢复声明、歧义引用修正、例外标准细化。 |
| 2026-05-27 14:30 | 项目初始化，文档体系建立。创建 DESIGN / DATABASE / FUNC_SPEC / DEV_GUIDE / ACCEPTANCE / CLAUDE / DEV_MAP 文档骨架。 |
| 2026-05-27 17:00 | 文档体系审计：修复 CLAUDE.md §0.1/§0.2 类型不对齐，修正 DEV_GUIDE @Published 矛盾，补充 FUNC_SPEC 事务边界/取消行为/模糊归档，新增 ACCEPTANCE M3 ViewModels。文档移入 docs/ 目录。 |
| 2026-05-27 18:30 | 全面文档交叉审计：修复 20 项逻辑漏洞与不一致（§0.1/§0.2 类型补全对齐、Excel 预填场景补全、事务策略矛盾修正、appendix 命名空间冲突消除、关联文档引用修正、离线验收补全等）。 |
| 2026-05-27 22:00 | 新增 `docs/EXCEL_PARSING.md`：基于 9 个深信服报价单的分析，定义两类型 Excel 格式、解析策略、输出结构与已知风险。FUNC_SPEC 新增 E23–E28 规则。DESIGN 待定项#1 标记为已完成。 |
| 2026-05-27 23:00 | 文档体系第二轮交叉审计修复：DATABASE 修正 CloudKit updated_at 技术陈述并补充服务端时间获取指南；DESIGN 修正 E1-E21→E1-E22、13→15 类任务；FUNC_SPEC 消除 E8 歧义、事务策略改为必须、渠道输入框和自动创建时机澄清；CLAUDE 新增分类复核机制/测试代码+项目配置任务类型/M3.1 通用校验/§0.3 同步表补全/措辞一致性；DEV_GUIDE 澄清 M3 平台归属和禁止事项#10；ACCEPTANCE 扩展 M2/M8 关联文档。 |
| 2026-05-27 23:30 | quotation_items 表补全 `created_at` 字段（与其余 5 张表对齐）。DATABASE §1.6 / ACCEPTANCE M1.6 / DEV_MAP 模型索引同步更新。 |
| 2026-05-28 00:00 | 第三轮文档交叉审计修复（12 项）：quotation_items 表重构（增加 `parent_item_id`/`description`/`unit`/`group_total_price`/`remark` 支持层级与完整产品信息）；versions 表增加 `quotation_number`/`quotation_date`；EXCEL_PARSING.md §5.3 JSON 存储方案改为关系表映射；FUNC_SPEC §2.1/§2.2 删除过时项目名校验与解析字段；CLAUDE.md §0.1/§0.2/§0.3/§5.1 纳入 EXCEL_PARSING.md 到强制工作流；DESIGN/ACCEPTANCE 编号 E1-E22→E1-E28；DEV_GUIDE ExcelTemplate→ExcelFormatTypes。 |
