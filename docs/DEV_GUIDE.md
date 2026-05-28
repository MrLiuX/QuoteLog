# QuoteLog 多 Agent 开发指南

> 本文档定义架构分层、模块切分、编码规范和协作约定。任何 Agent 开始编码前必须先查阅本文档。

---

## 一、架构分层

```
┌──────────────────────────────────────────────┐
│  SwiftUI Views                               │  视图层
│  仅负责 UI 渲染和用户交互，不持有业务状态      │
├──────────────────────────────────────────────┤
│  ViewModels（@Observable）                    │  状态层
│  管理 UI 状态，调用 DataService，处理业务逻辑  │
├──────────────────────────────────────────────┤
│  DataService（Swift Actor）                   │  数据层
│  封装 CloudKit 操作，线程安全，async/await    │
├──────────────────────────────────────────────┤
│  Models（struct, Codable）                    │  模型层
│  纯数据结构，与 CloudKit CKRecord 互转         │
├──────────────────────────────────────────────┤
│  CloudKit Private Database                    │  持久层
└──────────────────────────────────────────────┘
```

### 硬性约束

1. **View 不直接操作 CloudKit**，必须通过 ViewModel → DataService
2. **DataService 使用 Swift Actor** 保证线程安全
3. **不使用 Combine**，统一使用 Swift Concurrency（`async/await`）
4. **所有时间戳使用 CloudKit 服务端时间**，客户端不从 `Date()` 取时间
5. **平台差异代码**使用 `#if os(macOS)` / `#if os(iOS)` 条件编译，不在文件名或 target membership 上区分
6. **macOS target 和 iOS target 共享** Models / DataService / ViewModels 代码（通过双 target membership）

---

## 二、模块切分与开发顺序

### 2.1 模块清单

| 序号 | 模块 | 路径 | 依赖 | 说明 |
|------|------|------|------|------|
| M1 | Models | `Models/` | 无 | 6 个 model struct + CKRecord 互转 |
| M2 | DataService | `DataService/` | M1 | CRUD Actor，封装 CloudKit 操作 |
| M3 | ViewModels | `ViewModels/` | M2 | @Observable 状态管理。除 `ExcelImportViewModel` 仅 macOS 外，其余 ViewModel 均为双平台共享 |
| M4 | Customers Views | `Views/Customers/` | M3 | 客户列表、创建、编辑 |
| M5 | Channels Views | `Views/Channels/` | M3 | 渠道列表、创建、编辑 |
| M6 | Projects Views | `Views/Projects/` | M3 | 项目创建、编辑、详情、归档 |
| M7 | Quotes Views | `Views/Quotes/` | M3 | 版本列表、模糊报价追加、精确报价查看/下载 |
| M8 | Excel Import | `ExcelParser/` | M3 | 仅 macOS，拖入 → 解析 → 编辑 → 保存全流程。格式定义与解析策略详见 `docs/EXCEL_PARSING.md` |
| M9 | Search Views | `Views/Search/` | M3 | 全局搜索、结果分组展示 |
| M10 | Archive Views | `Views/Archive/` | M3 | 已归档项目浏览、搜索 |
| M11 | Shared Components | `Views/Components/` | 无 | 复用 UI 组件 |

### 2.2 强制开发顺序

```
M1 (Models) → M2 (DataService) → M3 (ViewModels) → M4~M11 (Views, 可并行)
                                                      M8 (ExcelParser, 仅macOS)
```

- M1-M2 必须串行（M2 依赖 M1）
- M3 依赖 M2 的接口定义，可与 M2 实现部分并行
- M4-M11 在 M3 完成后可并行开发
- M8（Excel 导入）是 macOS 专项，iOS target 不包含

### 2.3 模块间接口约定

每个 ViewModel：
- 通过 `DataService` actor 访问数据
- 不直接引用 CloudKit 框架（由 DataService 封装）
- 暴露 `@Observable` 属性供 View 绑定（不使用 Combine 的 `@Published`）

每个 View：
- 仅引用 ViewModel
- 不包含业务逻辑判断（逻辑在 ViewModel 中）
- 复杂交互通过 ViewModel 方法触发

---

## 三、编码规范

### 3.1 命名

| 类别 | 规范 | 示例 |
|------|------|------|
| 类型（struct/class/enum/actor） | PascalCase | `AccountStore`, `ProjectViewModel` |
| 属性/方法/变量 | camelCase | `fullName`, `fetchProjects()` |
| SwiftUI 视图 | 名词优先 | `CustomerListView`, `ProjectDetailView` |
| Model struct | 与表名对应 | `Account`, `Channel`, `Project`, `ProjectChannel`, `Version`, `QuotationItem` |
| DataService 方法 | CRUD 动词 + 对象名 | `createAccount()`, `fetchProjects()`, `updateChannel()`, `deleteCustomer()` |

### 3.2 代码风格

- 4 空格缩进
- 不在代码中写多行注释或 docstring（仅关键设计决策处用单行注释说明 WHY）
- 单一类型单一文件（每个 struct/class/actor 一个文件）
- 文件内逻辑分组用 `// MARK: -` 分隔

### 3.3 文件组织

```
QuoteLog/
├── Models/
│   ├── Account.swift
│   ├── Channel.swift
│   ├── Project.swift
│   ├── ProjectChannel.swift
│   ├── Version.swift
│   └── QuotationItem.swift
├── DataService/
│   ├── DataService.swift          # Actor 主入口
│   ├── AccountService.swift       # 客户 CRUD
│   ├── ChannelService.swift       # 渠道 CRUD
│   ├── ProjectService.swift       # 项目 + 归档 CRUD
│   ├── VersionService.swift       # 版本 CRUD
│   └── SearchService.swift        # 搜索查询
├── ViewModels/
│   ├── CustomerListViewModel.swift
│   ├── ChannelListViewModel.swift
│   ├── ProjectViewModel.swift
│   ├── QuoteViewModel.swift
│   ├── ExcelImportViewModel.swift   # 仅 macOS
│   ├── SearchViewModel.swift
│   └── ArchiveViewModel.swift
├── Views/
│   ├── Customers/
│   ├── Channels/
│   ├── Projects/
│   ├── Quotes/
│   ├── Archive/
│   ├── Search/
│   ├── Excel/                         # 仅 macOS target
│   └── Components/
├── ExcelParser/
│   ├── ExcelParser.swift            # 仅 macOS，解析引擎（A/B 类型判定、合并单元格展开、正则元数据提取、产品层级恢复）
│   └── ExcelFormatTypes.swift       # 仅 macOS，格式类型定义与列映射（详见 docs/EXCEL_PARSING.md）
├── Extensions/
└── Resources/
```

---

## 四、平台差异化处理

### 4.1 条件编译

```swift
#if os(macOS)
// macOS 专属代码（如 Excel 解析、拖入操作）
#endif

#if os(iOS)
// iOS 专属代码（如移动端适配 UI）
#endif
```

### 4.2 macOS 专属功能
- Excel 文件拖入和解析
- `ExcelParser/` 目录下代码仅在 macOS target 编译
- `ExcelImportViewModel` 仅在 macOS target 编译
- `ExcelImportView` 及其子视图仅在 macOS target 编译（依赖 `ExcelImportViewModel`）

### 4.3 iOS 专属行为
- 精确报价单的附件下载前检查同步状态
- 提示"文件正在上传"（若附件未同步完成）
- 产品明细等其他信息正常展示

### 4.4 共享代码
- 所有 Models、DataService、ViewModels（除 ExcelImportViewModel）
- 所有非 Excel 导入的 Views
- 通过双 target membership 实现共享

---

## 五、协作约定

### 5.1 开发流程

**强制工作流**以 `../CLAUDE.md §0` 为权威规范。所有 Agent 必须严格执行：

```
1. ../CLAUDE.md §0.1 — 按任务类型判定 → 按给定顺序阅读文档（不可跳过）
2. 开发实现（遵守 ../CLAUDE.md §1–4 通用准则）
3. ../CLAUDE.md §0.2 — 按任务类型逐项校验（全部通过方可停止）
4. ../CLAUDE.md §0.3 — 同步修改相关文档（含 DEV_MAP.md 更新，强制执行）
```

本文档（DEV_GUIDE.md）提供架构分层、模块切分和编码规范细节，属于 §0.1 阅读路径中的必备文档。

### 5.2 数据刷新约定

- **`.onAppear` 重新加载**：所有详情页（项目详情、归档详情等）在 `.onAppear` / `.task` 中重新调用 ViewModel 的加载方法，确保展示最新数据。
- **级联更新依赖此约定**：客户名/渠道名修改后，关联项目详情页在下次进入时通过重新加载反映新名称（非实时推送）。

### 5.3 修改原则

文档同步分为两个阶段，与 `../CLAUDE.md §0` 的工作流协同：

- **阶段 A（编码前）**：修改任何已知业务规则前，**必须先更新 FUNC_SPEC.md** 对应章节和 **RULES.md** 对应规则编号，再改代码。若代码实现与文档冲突，**先修订文档或向用户确认**，再动代码（与 `../CLAUDE.md §0.1` 一致）。
- **阶段 B（编码后，`../CLAUDE.md §0.3`）**：编码过程中发现的新规则、新增/修改/删除的 Model 字段、DataService 方法、View/ViewModel、文件等，在完工前统一同步到对应文档。此阶段是兜底检查，确保所有代码变更都反映到了文档中，不因阶段 A 已更新部分文档而跳过。

具体同步规则：
- 新增功能须在 FUNC_SPEC.md 补全行为描述，在 `docs/RULES.md` 补全规则编号和详情
- 新增表/字段须更新 DATABASE.md
- 新增文件/方法/路由须更新 DEV_MAP.md（见 `../CLAUDE.md §6.2`）
- 通用修改准则（简洁优先、精准修改、不重构不相关代码等）见 `../CLAUDE.md §1–4`

### 5.4 Git 约定

- 每个模块一个 feature branch
- Commit message 格式：`[模块名] 简要描述`
  - 例：`[M1] Add Account and Channel models with CKRecord conversion`
  - 例：`[M8] Implement Excel drag-drop and parsing flow`
- 不推送未通过 BuildProject 的代码

### 5.5 构建验证

- 每个模块完成后执行 `BuildProject` 确认编译通过
- **BuildProject 定义**：在 Xcode 中分别选择 macOS target 和 iOS target，各执行一次 `Product → Build`（⌘B）。两个 target 均编译通过方可声称"BuildProject 通过"。Agent G（仅 macOS）只需编译 macOS target
- 使用 `XcodeRefreshCodeIssuesInFile` 快速检查单个文件诊断
- 在提交前确保 macOS target 和 iOS target 均编译通过

### 5.6 RenderPreview 验证

Agent 提示词 §4 中提到的 `RenderPreview` 指以下任一方式：
- **Xcode SwiftUI Preview**：在 Xcode 中打开 SwiftUI View 文件，使用 Canvas 预览（⌥⌘↩）。需提供示例数据使预览有意义
- **实际运行**：如无法使用 Preview（如依赖 CloudKit 数据），则在模拟器或真机上运行应用验证 UI

---

## 六、禁止事项

1. ❌ 在 View 中直接调用 CloudKit API
2. ❌ 使用 Combine（统一 async/await）
3. ❌ 使用 `Date()` 生成时间戳（统一使用 `CKRecord.creationDate` / `CKRecord.modificationDate` 系统字段，CloudKit 在服务端自动设置，禁止在 `toRecord()` 中写入自定义时间戳字段）
4. ❌ 在 View 中编写业务逻辑判断
5. ❌ 修改数据模型字段但不更新 DATABASE.md
6. ❌ 新增业务规则但不更新 FUNC_SPEC.md 和 `docs/RULES.md`
7. ❌ 不经 BuildProject 验证就声称完成
8. ❌ 对版本记录提供编辑或删除功能
9. ❌ 在 iOS target 中编译 ExcelParser 代码
10. ❌ 使用 `#available(iOS)` / `#available(macOS)` 做平台判断。`#available` 是**运行时 OS 版本检查**（如"仅在 iOS 18+ 执行"），不应用于编译时平台分支。平台区分应使用 `#if os(iOS)` / `#if os(macOS)` 编译时条件，确保代码在非目标平台完全不编译。
