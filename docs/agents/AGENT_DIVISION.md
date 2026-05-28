# QuoteLog Agent 分工文档

> 本文档定义各 Agent 的职责边界、依赖关系、分支命名和交付物。配套的协同开发约束文档为 `docs/COLLABORATION.md`（所有 Agent 的**唯一真相来源**）。

---

## 一、开发 Agent 总览

| Agent | 模块编号 | 模块名称 | 职责摘要 | 依赖 | 分支名 |
|-------|---------|---------|---------|------|--------|
| **Agent A** | M1 | Models 层 | 6 个 model struct + CKRecord 互转 | 无 | `feature/m1-models` |
| **Agent B** | M2 | DataService 层 | CRUD Actor，封装全部 CloudKit 操作 | Agent A 类型定义 | `feature/m2-dataservice` |
| **Agent C** | M3 | ViewModels 层 | @Observable 状态管理，全部业务逻辑 | Agent A 类型 + Agent B 方法签名 | `feature/m3-viewmodels` |
| **Agent D** | M4+M5 | 客户与渠道视图 | 客户/渠道列表、创建、编辑、删除 UI | Agent C ViewModel 接口 | `feature/m4-m5-customers-channels` |
| **Agent E** | M6 | 项目管理视图 | 项目创建、编辑、详情、归档确认 UI | Agent C ViewModel 接口 | `feature/m6-projects` |
| **Agent F** | M7 | 报价与版本视图 | 版本列表、模糊报价追加、精确报价查看 UI | Agent C ViewModel 接口 | `feature/m7-quotes` |
| **Agent G** | M8 | Excel 导入（仅 macOS） | ExcelParser 解析引擎 + 拖入→解析→编辑→5步保存全流程 | Agent C ViewModel 接口 | `feature/m8-excel-import` |
| **Agent H** | M9+M10 | 搜索与归档视图 | 全局搜索、结果分组展示、归档项目浏览/搜索 UI | Agent C ViewModel 接口 | `feature/m9-m10-search-archive` |
| **Agent I** | M11 | 共享组件 | 可复用 UI 组件（搜索下拉选择器、金额输入框、确认弹窗、错误提示） | 无 | `feature/m11-shared-components` |

---

## 二、并行开发策略

```
阶段 1（并行启动）:
  Agent A (M1 Models) ─────────────────────┐
  Agent I (M11 共享组件) ───────────────────┤ 无代码依赖
                                            │
阶段 2（A 接口就绪后）:                       │
  Agent B (M2 DataService) ←───────────────┘ 依赖 Agent A 类型签名
                                            │
阶段 3（B 接口就绪后）:                       │
  Agent C (M3 ViewModels) ←────────────────┘ 依赖 Agent A 类型 + Agent B 方法签名
                                            │
阶段 4（C 接口就绪后，全部并行）:              │
  Agent D (M4+M5 客户+渠道视图) ←────────────┤
  Agent E (M6 项目视图) ←───────────────────┤
  Agent F (M7 报价视图) ←───────────────────┼ 依赖 Agent C ViewModel 接口
  Agent G (M8 Excel导入) ←──────────────────┤
  Agent H (M9+M10 搜索+归档) ←──────────────┘
```

> **关键约定**：Agent A/B/C 的输出物是后续所有 Agent 的输入。上游 Agent 应在完成**接口定义**（类型签名/方法签名）后立即提交，使下游 Agent 可以基于 `docs/COLLABORATION.md` 并行编码，无需等待上游完整实现。

---

## 三、协作约束文档位置

所有 Agent 开发时的唯一真相来源：

| 文档 | 路径 | 关注章节 |
|------|------|----------|
| **协同开发约束** | `docs/COLLABORATION.md` | 全部必读 |
| 项目总览与架构 | `docs/DESIGN.md` | §一~§四 |
| 数据库设计 | `docs/DATABASE.md` | §一 表结构，§三 关键决策，§四 CK 映射 |
| 功能约束与交互 | `docs/FUNC_SPEC.md` | 按模块对应章节 |
| 业务规则全集 | `docs/RULES.md` | 按模块对应编号 |
| Excel 解析设计 | `docs/EXCEL_PARSING.md` | 全文（Agent G 专用） |
| 开发指南 | `docs/DEV_GUIDE.md` | §三 编码规范，§六 禁止事项 |
| 开发详情表 | `docs/DEV_MAP.md` | 文件职责索引 |
| 验收清单 | `docs/acceptance/M*.md` | 按模块对应文件 |
| Agent 行为规范 | `CLAUDE.md` | §0 强制工作流 |

---

## 四、各 Agent 交付物清单

> **实现顺序指导**：各 Agent 在开发时应标注文件实现顺序。无编译依赖的 View 文件可任意顺序，但建议从核心到外围。Agent B（6 个 Service）建议按 AccountService → ChannelService → ProjectService → VersionService → SearchService 顺序实现（学习曲线递增）。

### Agent A — Models 层
- [ ] `Models/Account.swift`
- [ ] `Models/Channel.swift`
- [ ] `Models/Project.swift`
- [ ] `Models/ProjectChannel.swift`
- [ ] `Models/Version.swift`
- [ ] `Models/QuotationItem.swift`
- [ ] 验收：`docs/acceptance/M1_models.md` 全部 ✅

### Agent B — DataService 层
- [ ] `DataService/DataService.swift`
- [ ] `DataService/AccountService.swift`
- [ ] `DataService/ChannelService.swift`
- [ ] `DataService/ProjectService.swift`
- [ ] `DataService/VersionService.swift`
- [ ] `DataService/SearchService.swift`
- [ ] `Extensions/String+Cleanup.swift`
- [ ] 验收：`docs/acceptance/M2_dataservice.md` 全部 ✅

### Agent C — ViewModels 层
- [ ] `ViewModels/CustomerListViewModel.swift`
- [ ] `ViewModels/ChannelListViewModel.swift`
- [ ] `ViewModels/ProjectListViewModel.swift`
- [ ] `ViewModels/ProjectViewModel.swift`
- [ ] `ViewModels/QuoteViewModel.swift`
- [ ] `ViewModels/ExcelImportViewModel.swift`（仅 macOS）
- [ ] `ViewModels/SearchViewModel.swift`
- [ ] `ViewModels/ArchiveViewModel.swift`
- [ ] 验收：`docs/acceptance/M3_viewmodels.md` 全部 ✅

### Agent D — 客户与渠道视图
- [ ] `Views/Customers/CustomerListView.swift`
- [ ] `Views/Customers/CustomerEditView.swift`
- [ ] `Views/Customers/CustomerRowView.swift`
- [ ] `Views/Channels/ChannelListView.swift`
- [ ] `Views/Channels/ChannelEditView.swift`
- [ ] `Views/Channels/ChannelRowView.swift`
- [ ] 验收：`docs/acceptance/M4_customers.md` + `docs/acceptance/M5_channels.md` 全部 ✅

### Agent E — 项目管理视图
- [ ] `Views/Projects/ProjectListView.swift`
- [ ] `Views/Projects/ProjectCreateView.swift`
- [ ] `Views/Projects/ProjectDetailView.swift`
- [ ] `Views/Projects/ProjectEditView.swift`
- [ ] 验收：`docs/acceptance/M6_projects.md` 全部 ✅

### Agent F — 报价与版本视图
- [ ] `Views/Quotes/VersionListView.swift`
- [ ] `Views/Quotes/EstimateAddView.swift`
- [ ] `Views/Quotes/QuotationDetailView.swift`
- [ ] 验收：`docs/acceptance/M7_quotes.md` 全部 ✅

### Agent G — Excel 导入（仅 macOS）
- [ ] `ExcelParser/ExcelFormatTypes.swift`（格式类型定义与列映射枚举）
- [ ] `ExcelParser/ExcelParser.swift`（A/B 类型判定、合并展开、正则提取、层级恢复）
- [ ] `Views/Excel/ExcelImportView.swift`
- [ ] `Views/Excel/CandidateSelectionView.swift`
- [ ] `Views/Excel/ExcelEditView.swift`
- [ ] 验收：`docs/acceptance/M8_excel_import.md` 全部 ✅

### Agent H — 搜索与归档视图
- [ ] `Views/Search/SearchView.swift`
- [ ] `Views/Search/SearchResultView.swift`
- [ ] `Views/Archive/ArchiveListView.swift`
- [ ] `Views/Archive/ArchiveDetailView.swift`
- [ ] 验收：`docs/acceptance/M9_search.md` + `docs/acceptance/M10_archive.md` 全部 ✅

### Agent I — 共享组件
- [ ] `Views/Components/SearchDropdownSelector.swift`
- [ ] `Views/Components/AmountInputField.swift`
- [ ] `Views/Components/ConfirmDialog.swift`
- [ ] `Views/Components/ErrorToast.swift`
- [ ] 验收：`docs/acceptance/M11_shared_components.md` 全部 ✅

---

## 五、架构审查 Agent 总览

> 以下 3 个 Agent 在**开发动工前**执行，负责审查全部文档的完整性、一致性和可执行性。审查发现分别输出到独立文件（避免并行写入竞态），由项目负责人统一确认后修订，再启动开发 Agent。

| Agent | 审查范围 | 核心任务 | 输出 |
|-------|---------|---------|------|
| **Agent J1** | 功能规格文档 | 功能完整性审查：逻辑漏洞、约束不清晰、文档内部引用错误 | `REVIEW_J1_FUNCTIONAL.md` |
| **Agent J2** | 多 Agent 协作文档 | 协作部署审查：模块划分、接口定义、调度依赖、协作流程 | `REVIEW_J2_COLLABORATION.md` |
| **Agent J3** | 全部文档交叉比对 | 功能与分工交叉审查：功能遗漏、责任真空、逻辑互斥、验收盲区 | `REVIEW_J3_CROSS.md` |

### 审查 Agent 执行顺序

```
Agent J1 (功能完整性审查)
Agent J2 (协作部署审查)    ← 三者可真正并行执行
Agent J3 (交叉审查)        ← 输出均为独立文件，无竞态条件

        ↓ 全部完成后
项目负责人统一审阅三份审查报告
        ↓
修订各源文档
        ↓
启动 Agent A~I 开发
```

### 审查通过标准

| 严重程度 | 处理要求 |
|----------|---------|
| **P0 (阻塞)** | 发现任何 P0 问题 → 审查**不通过**，对应开发 Agent 不可启动。待所有 P0 问题修复后重新审查 |
| **P1 (高)** | 发现 P1 问题 → 对应开发 Agent 可在问题修复后启动，不需重新审查（修复由项目负责人确认） |
| **P2 (中)** | 记录问题，可在开发过程中逐步修复 |
| **P3 (低)** | 记录问题，不阻塞开发 |

### 审查 Agent 文件索引

| Agent | 提示词文件 | 阅读文件数 | 审查清单项数 |
|-------|----------|-----------|------------|
| **J1** | `AGENT_J1_functional_review.md` | 18 个 | 5 大板块，~30 项 |
| **J2** | `AGENT_J2_collaboration_review.md` | 15 个 | 5 大板块，~25 项 |
| **J3** | `AGENT_J3_cross_review.md` | 全部文档（分 9 步交叉比对） | 3 大板块，~20 项 |

### 审查 Agent 行为约束

1. **只审查，不修改**：任何发现只输出到各自审查报告，不直接修改源文档
2. **标注严重程度**：每个发现问题标 P0（阻塞）/P1（高）/P2（中）/P3（低）
3. **不确定就标记**：无法确定意图的问题标记 `[待澄清]`，不自行推断
4. **并行独立执行**：J1/J2/J3 输出到三个独立文件，可真正并行执行，互不影响
5. **发现任何 P0 问题 → 审查不通过**，开发不可启动，必须全部修复后重新审查

---

## 六、跨 Agent 问题上报协议

> 开发过程中，Agent 必然发现文档遗漏、接口冲突、上下游逻辑矛盾等问题。此协议确保问题可追踪、可追溯、不丢失。

### 6.1 上报场景

| 场景 | 示例 | 处理方式 |
|------|------|---------|
| **上游接口不足** | Agent B 发现 COLLABORATION.md 缺少某查询方法 | 按 CLAUDE.md §0.4 暂停，向项目负责人报告 |
| **下游需求矛盾** | Agent C 发现 FUNC_SPEC 中的交互约束与 RULES 冲突 | 暂停，引用双文档原文，报告矛盾 |
| **隐式依赖发现** | Agent E 发现需要 Agent I 未定义的组件 | 在 AGENT_DIVISION.md 本文件中追加依赖声明 |
| **验收项不可测** | Agent D 发现 acceptance 中有无法验证的项 | 标注 `[待澄清]`，记录原因 |

### 6.2 上报格式

Agent 发现问题后，在 `docs/issue.md` 末尾追加一条记录：

```markdown
### [Agent X] — YYYY-MM-DD HH:MM

- **严重程度**：P0 / P1 / P2 / P3
- **影响范围**：[上游 Agent] / [下游 Agent] / [文档]
- **问题描述**：（引用相关文档原文）
- **建议方案**：（至少一个）
- **状态**：待确认 / 已确认 / 已修复
```

### 6.3 处理流程

```
Agent 发现问题
      ↓
按 CLAUDE.md §0.4 暂停编码
      ↓
在 docs/issue.md 追加记录
      ↓
项目负责人确认处理方向
      ↓
修订相关文档（按 §0.4 交叉审核流程）
      ↓
Agent 恢复编码
      ↓
问题状态更新为"已修复"
```

### 6.4 责任边界

- **文档缺失/模糊**：发现者记录，项目负责人修订。不可自行填补
- **上下游接口不兼容**：上下游双方 Agent 各自记录，项目负责人仲裁
- **跨模块逻辑冲突**：记录到 issue.md，标注冲突双方 Agent 和文档出处
- **验收盲区**：记录到 issue.md，相关 acceptance 文档对应补充验收项
