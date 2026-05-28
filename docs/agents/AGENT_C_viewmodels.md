# Agent C — ViewModels 层 (M3) 开发提示词

> **目标**：实现全部 ViewModel，使用 `@Observable` 宏管理 UI 状态，编排 DataService 调用，处理全部业务逻辑。

---

## 1. 要实现的功能

实现 QuoteLog 的**全部 ViewModel 层**（状态管理层）。ViewModel 是 View 和 DataService 之间的桥梁，负责：
- 管理 UI 绑定状态（`@Observable` 属性）
- 编排 DataService 调用序列（如 Excel 导入 5 步保存）
- 处理业务逻辑（客户绑定状态机、排序、过滤、确认弹窗状态）
- 暴露错误状态供 View 展示
- 管理异步任务的 `Task` 生命周期

### 具体交付物

| 文件 | 内容 | 平台 |
|------|------|------|
| `ViewModels/CustomerListViewModel.swift` | 客户列表状态、CRUD 编排 | 双端 |
| `ViewModels/ChannelListViewModel.swift` | 渠道列表状态、CRUD 编排 | 双端 |
| `ViewModels/ProjectListViewModel.swift` | 项目列表状态、按归档/客户过滤 | 双端 |
| `ViewModels/ProjectViewModel.swift` | 项目详情/编辑/归档状态、客户绑定状态机 | 双端 |
| `ViewModels/QuoteViewModel.swift` | 版本列表排序、模糊报价追加、精确报价明细加载 | 双端 |
| `ViewModels/ExcelImportViewModel.swift` | Excel 拖入→解析→5步保存全流程编排 | **仅 macOS** |
| `ViewModels/SearchViewModel.swift` | 全局搜索、分组结果展示、折叠展开控制 | 双端 |
| `ViewModels/ArchiveViewModel.swift` | 归档项目列表、独立搜索 | 双端 |

---

## 2. 开发前必读文档

按照以下顺序阅读（不可跳过）：

1. **`docs/COLLABORATION.md`** — 全文。§三 提供你消费的 Model 类型；§四 提供你调用的 DataService 方法签名和 Error 类型；§五 定义了你必须严格实现的所有 ViewModel 属性和方法签名。
2. **`docs/FUNC_SPEC.md`** — 按模块通读对应章节（详见下表）。
3. **`docs/RULES.md`** — 按模块核对对应规则编号。
4. **`docs/DATABASE.md`** — §一 了解表结构和字段约束（用于理解数据模型）。
5. **`docs/DESIGN.md`** — §三~§四 架构决策与核心业务规则速查。
6. **`docs/DEV_GUIDE.md`** — §三~§六（编码规范、禁止事项）。
7. **`docs/acceptance/M3_viewmodels.md`** — 逐项自检清单，全部 ✅ 方可提交。
8. **`docs/acceptance/M4_customers.md`** + **`docs/acceptance/M5_channels.md`** + **`docs/acceptance/M6_projects.md`** + **`docs/acceptance/M7_quotes.md`** + **`docs/acceptance/M8_excel_import.md`** + **`docs/acceptance/M9_search.md`** + **`docs/acceptance/M10_archive.md`** — 下游 View Agent 的验收标准，ViewModel 接口设计须确保这些验收项可被实现。
9. **`docs/DEV_MAP.md`** — 确认 ViewModel↔View 映射表对齐。

### 各 ViewModel 对应 FUNC_SPEC/RULES 章节

| ViewModel | FUNC_SPEC 章节 | RULES 编号 |
|-----------|---------------|-----------|
| CustomerListViewModel | §三（客户在项目中的行为）| C1-C6 |
| ChannelListViewModel | §四 渠道管理交互 | CH1-CH5 |
| ProjectViewModel | §三 常规项目管理 + §七 归档 | P1-P9 |
| QuoteViewModel | §五 版本管理 + §八 附件上传 | V1-V6, A1-A3 |
| ExcelImportViewModel | §二 Excel 导入完整交互流程 | E1-E31 |
| SearchViewModel | §六 搜索与查看 | S1-S8 |
| ArchiveViewModel | §七 归档行为规范 + §六 §6.3 | P8-P9, S8 |

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。完整接口定义以 `docs/COLLABORATION.md` §五 为准。若摘要与 COLLABORATION.md 冲突，以 COLLABORATION.md 为准。

**严格按 `docs/COLLABORATION.md` §五「ViewModel 接口定义」中的属性和方法签名实现**。关键约束：

### 通用要求
- 所有 ViewModel 使用 `@Observable` 宏（Swift 5.9+），**禁止** Combine `@Published`
- 通过 `DataService.shared` 访问数据，**禁止**直接引用 CloudKit
- 所有异步操作使用 `async/await`，使用 `Task { }` 在方法内部管理
- 错误状态通过 `errorMessage: String?` 属性暴露给 View
- 操作结果通过返回 `Bool` 指示成功/失败（或 Void 通过 errorMessage 隐式传达）

### CustomerListViewModel
- `loadAccounts`：调用 `accountService.fetchAccounts`，按 searchText 过滤
- `createAccount`：调用 `accountService.createAccount`，catch `AccountError.duplicateName` → 设置 errorMessage
- `deleteAccount`：调用 `accountService.deleteAccount`，catch `AccountError.hasProjectReference` → 设置 errorMessage
- `filteredAccounts`：本地过滤 searchText（前缀/包含，不区分大小写）

### ChannelListViewModel
- 同上，对应 ChannelService 方法和 `ChannelError`

### ProjectViewModel
- `createProject`：须验证客户不为空（正式客户或模糊文本），项目名不为空
- `bindCustomer`：仅 `customerId==nil` 时可调用，已绑定则不执行
- `archiveProject`：设置 `showArchiveConfirmation=true`，用户确认后调用 `projectService.archiveProject`
- 归档后所有写操作入口置灰（isArchived==true 时拒绝操作）

### QuoteViewModel
- `sortedVersions`：`(createdAt ASC, id ASC)` 排序，ESTIMATE/QUOTATION 混合
- `addEstimate`：验证 totalAmount > 0 且非空
- `loadQuotationDetail`：仅 QUOTATION 版本可调用，调用 `versionService.fetchQuotationItems`

### ExcelImportViewModel（仅 macOS）
- **5 步保存顺序**：确定项目 → 客户绑定 → 渠道关联 → 创建版本 → 返回
- **事务策略**：在内存中准备所有数据，最后统一通过 `addQuotation` 批量写入。任一步失败全部丢弃
- **客户更换确认**：原绑定不同客户 → 设置 `showConfirmReplaceCustomer=true` → 用户确认后覆盖，取消则终止保存
- **红色警告消失**：用户修改客户字段（与预填值不同）→ `showCustomerConflictWarning=false` 且不重现

### SearchViewModel
- `performSearch`：调用 `searchService.search(query:)`
- 分组展开/折叠，每组默认 20 条

### ArchiveViewModel
- 独立搜索，仅按项目名，与全局搜索隔离

---

## 4. 开发分支与流程

1. **创建分支**：从 `feature/m2-dataservice`（等待 Agent B 合并后）创建 `feature/m3-viewmodels`
2. **开发实现**：按 `docs/COLLABORATION.md` §五 实现所有 ViewModel
3. **自检验收**：按 `docs/acceptance/M3_viewmodels.md` 逐项自检，每项 ✅
4. **编译验证**：执行 `BuildProject`，确保 macOS 和 iOS target 均编译通过
5. **文档同步**：按 `CLAUDE.md §0.3` 审视变更，同步更新 `docs/FUNC_SPEC.md` 和 DEV_MAP.md
6. **提交合并**：编译通过后方可提交 PR 合并

---

## 5. 必须遵守的约束

- **技术栈**：Swift 5.9+，`@Observable` 宏，async/await。**禁止 Combine**
- **接口一致性**：属性和方法签名必须与 COLLABORATION.md §五 完全一致（View 层依赖这些签名）
- **数据访问**：仅通过 `DataService.shared.*Service` 访问，不直接引用 CloudKit
- **并发**：使用 `Task { }` 管理异步操作生命周期，避免 data race
- **错误处理**：catch DataService Error → 设置 `errorMessage` 属性 → View 层展示
- **时间戳**：不从 `Date()` 生成，所有时间戳来自 DataService 返回的 Model
- **平台差异**：ExcelImportViewModel 仅 macOS target，使用 `#if os(macOS)` 包裹整个文件
- **代码风格**：4 空格缩进，单一类型单一文件
- **禁止**：View 中编写业务逻辑；使用 Combine；修改已定义的接口签名
