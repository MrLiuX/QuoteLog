# QuoteLog 多 Agent 协同开发约束文档 v1.0

> **定位**：本文档是多 Agent 并行开发的**唯一真相来源（Single Source of Truth）**。所有 Agent 必须严格按照本文档定义的接口、类型、命名规范和目录结构进行开发。任何偏离都视为违规，须先修订本文档再动代码。

---

## 一、Agent 分工总览

| Agent | 模块 | 职责 | 依赖 |
|-------|------|------|------|
| **Agent A** | M1 — Models | 6 个 model struct + CKRecord 互转 | 无 |
| **Agent B** | M2 — DataService | CRUD Actor，封装全部 CloudKit 操作 | Agent A 类型定义 |
| **Agent C** | M3 — ViewModels | @Observable 状态管理，业务逻辑 | Agent A 类型 + Agent B 方法签名 |
| **Agent D** | M4+M5 — 客户与渠道视图 | 客户/渠道列表、创建、编辑 UI | Agent C ViewModel 接口 |
| **Agent E** | M6 — 项目管理视图 | 项目创建、编辑、详情、归档 UI | Agent C ViewModel 接口 |
| **Agent F** | M7 — 报价与版本视图 | 版本列表、模糊报价追加、精确报价查看 | Agent C ViewModel 接口 |
| **Agent G** | M8 — Excel 导入（仅 macOS） | 拖入→解析→编辑→保存全流程 | Agent C ViewModel 接口 + ExcelParser |
| **Agent H** | M9+M10 — 搜索与归档视图 | 全局搜索、结果分组展示、归档浏览 | Agent C ViewModel 接口 |
| **Agent I** | M11 — 共享组件 | 可复用 UI 组件（无数据依赖） | 无 |

### 并行开发策略

```
阶段 1（并行启动）: Agent A (Models) + Agent I (共享组件)  ← 无代码依赖
阶段 2（A 接口就绪后）: Agent B (DataService)              ← 依赖 Agent A 类型签名
阶段 3（B 接口就绪后）: Agent C (ViewModels)               ← 依赖 Agent A 类型 + Agent B 方法签名
阶段 4（C 接口就绪后）: Agent D/E/F/G/H 并行              ← 依赖 Agent C ViewModel 接口
```

> **关键约定**：Agent A/B/C 完成后应尽快输出**类型定义和方法签名**（而非完成全部实现），使下游 Agent 可以基于接口并行编码。接口定义以本文档 §三~§五 为准，上游 Agent 不得偏离。

---

## 二、统一命名规范

### 2.1 类型命名

| 类别 | 规范 | 示例 |
|------|------|------|
| Model struct | 与 CloudKit Record Type 一致，PascalCase | `Account`, `Channel`, `Project`, `ProjectChannel`, `Version`, `QuotationItem` |
| DataService Actor | `*Service` 后缀 | `AccountService`, `ChannelService`, `ProjectService`, `VersionService`, `SearchService` |
| ViewModel | `*ViewModel` 后缀 | `CustomerListViewModel`, `ProjectViewModel`, `ExcelImportViewModel` |
| SwiftUI View | `*View` 后缀，名词优先 | `CustomerListView`, `ProjectDetailView`, `SearchView` |
| Excel 类型 | `Excel*` 前缀 | `ExcelParseResult`, `ExcelParser`, `ExcelType` |

### 2.2 方法命名

| 操作 | 动词规范 | 示例 |
|------|---------|------|
| 新增 | `create*` / `add*` | `createAccount()`, `addEstimate()`, `addQuotation()` |
| 查询多条 | `fetch*` | `fetchAccounts(search:)`, `fetchVersions(projectChannelId:)` |
| 查询单条 | `fetch*` (单数) | `fetchAccount(id:)`, `fetchProject(id:)` |
| 更新 | `update*` | `updateAccount(id:fullName:shortName:)` |
| 删除 | `delete*` | `deleteAccount(id:)`, `deleteChannel(id:)` |
| 搜索 | `search*` | `search(query:)`, `searchArchive(query:)` |
| 归档 | `archive*` | `archiveProject(id:)` |

### 2.3 属性/变量命名

- camelCase：`fullName`, `totalAmount`, `isArchived`, `projectChannelId`
- 布尔属性使用 `is*` / `has*` 前缀
- Optional 属性不加 `maybe`/`optional` 前缀
- 数组属性使用复数：`items`, `versions`, `accounts`

---

## 三、共享类型定义（Agent A 实现，全局引用）

### 3.1 类型别名与枚举

```swift
import Foundation
import CloudKit

// MARK: - 版本类型枚举
// CKRecord 存储格式：String（"ESTIMATE" / "QUOTATION"），非整数
enum VersionType: String, Codable, CaseIterable {
    case estimate = "ESTIMATE"     // 模糊报价
    case quotation = "QUOTATION"   // 精确报价单
}
```

### 3.2 Account（正式客户表 `accounts`）

```swift
struct Account: Identifiable, Codable, Equatable {
    let id: UUID
    var fullName: String
    var shortName: String
    let createdAt: Date
    let updatedAt: Date

    // CKRecord 互转
    init(record: CKRecord) { /* Agent A 实现 */ }
    func toRecord() -> CKRecord { /* Agent A 实现 */ }

    // 业务用 init
    init(id: UUID = UUID(), fullName: String, shortName: String,
         createdAt: Date, updatedAt: Date)
}
```

**字段约束**：
- `full_name` → `fullName`：非空，全局唯一（忽略大小写+去首尾空格）
- `short_name` → `shortName`：非空，全局唯一（同上）
- `created_at` → `createdAt`：取自 `CKRecord.creationDate`
- `updated_at` → `updatedAt`：取自 `CKRecord.modificationDate`

### 3.3 Channel（渠道表 `channels`）

```swift
struct Channel: Identifiable, Codable, Equatable {
    let id: UUID
    var name: String
    let createdAt: Date
    let updatedAt: Date

    init(record: CKRecord)
    func toRecord() -> CKRecord
    init(id: UUID = UUID(), name: String, createdAt: Date, updatedAt: Date)
}
```

**字段约束**：
- `name`：非空，全局唯一（忽略大小写+去首尾空格）

### 3.4 Project（项目表 `projects`）

```swift
struct Project: Identifiable, Codable, Equatable {
    let id: UUID
    var name: String
    var customerText: String?           // 模糊客户文本
    var customerId: UUID?               // 绑定正式客户的 FK
    var isArchived: Bool
    var archivedCustomerName: String?   // 归档快照
    var archivedCustomerShort: String?  // 归档快照
    let createdAt: Date
    let updatedAt: Date

    init(record: CKRecord)
    func toRecord() -> CKRecord
    init(id: UUID = UUID(), name: String, customerText: String? = nil,
         customerId: UUID? = nil, isArchived: Bool = false,
         archivedCustomerName: String? = nil, archivedCustomerShort: String? = nil,
         createdAt: Date, updatedAt: Date)
}
```

**字段约束**：
- `name`：非空，全局唯一（仅限未归档项目）
- `customer_id` 非空时 `customer_text` 只读
- `is_archived` 默认 `false`

### 3.5 ProjectChannel（项目-渠道关联表）

```swift
struct ProjectChannel: Identifiable, Codable, Equatable {
    let id: UUID
    let projectId: UUID
    let channelId: UUID
    var archivedChannelName: String?   // 归档快照
    let createdAt: Date

    init(record: CKRecord)
    func toRecord() -> CKRecord
    init(id: UUID = UUID(), projectId: UUID, channelId: UUID,
         archivedChannelName: String? = nil, createdAt: Date)
}
```

**约束**：`(projectId, channelId)` 组合唯一。

### 3.6 Version（版本记录表 `versions`）

```swift
struct Version: Identifiable, Codable, Equatable {
    let id: UUID
    let projectChannelId: UUID
    let type: VersionType
    var totalAmount: Decimal
    var notes: String?
    var attachmentPath: String?         // 原始 Excel 文件路径，仅 QUOTATION（预留字段，附件上传暂不实现）
    var quotationNumber: String?       // 报价单号，仅 QUOTATION
    var quotationDate: String?         // 报价日期，仅 QUOTATION
    let createdAt: Date
    let updatedAt: Date              // 因版本只增不删，恒等于 createdAt；可实现为计算属性 `var updatedAt: Date { createdAt }`

    init(record: CKRecord)
    func toRecord() -> CKRecord
    init(id: UUID = UUID(), projectChannelId: UUID, type: VersionType,
         totalAmount: Decimal, notes: String? = nil,
         attachmentPath: String? = nil, quotationNumber: String? = nil,
         quotationDate: String? = nil, createdAt: Date, updatedAt: Date)
}
```

**约束**：
- `type == .estimate` 时，`attachmentPath`/`quotationNumber`/`quotationDate` 必须为 nil
- 版本创建后不可编辑/删除（只增不删）
- 排序 `(createdAt ASC, id ASC)`

### 3.7 QuotationItem（精确报价单明细表）

```swift
struct QuotationItem: Identifiable, Codable, Equatable {
    let id: UUID
    let versionId: UUID
    var parentItemId: UUID?            // 父级 FK，子项指向主产品
    var productName: String?           // 主产品行有值，子项 NULL
    var specification: String?         // 产品型号，子项 NULL
    var description: String?           // 产品说明
    var unit: String?                  // 单位
    var unitPrice: Decimal
    var quantity: Decimal
    var totalPrice: Decimal            // 取自 Excel，不重算
    var groupTotalPrice: Decimal?      // 产品组总价，仅主产品行
    var remark: String?               // 产品备注
    var sortOrder: Int
    let createdAt: Date

    init(record: CKRecord)
    func toRecord() -> CKRecord
    init(id: UUID = UUID(), versionId: UUID, parentItemId: UUID? = nil,
         productName: String? = nil, specification: String? = nil,
         description: String? = nil, unit: String? = nil,
         unitPrice: Decimal, quantity: Decimal, totalPrice: Decimal,
         groupTotalPrice: Decimal? = nil, remark: String? = nil,
         sortOrder: Int = 0, createdAt: Date)
}
```

### 3.8 CKRecord Type 映射与字段命名

**CKRecord 键名统一使用 snake_case**（与 CloudKit 服务端字段名一致）：

| Model | CloudKit Record Type | 键名示例 |
|-------|---------------------|---------|
| `Account` | `"Account"` | `"full_name"`, `"short_name"` |
| `Channel` | `"Channel"` | `"name"` |
| `Project` | `"Project"` | `"customer_text"`, `"customer_id"`, `"is_archived"`, `"archived_customer_name"`, `"archived_customer_short"` |
| `ProjectChannel` | `"ProjectChannel"` | `"project_id"`, `"channel_id"`, `"archived_channel_name"` |
| `Version` | `"Version"` | `"project_channel_id"`, `"type"`, `"total_amount"`, `"quotation_number"`, `"quotation_date"` |
| `QuotationItem` | `"QuotationItem"` | `"version_id"`, `"parent_item_id"`, `"product_name"`, `"specification"`, `"unit_price"`, `"total_price"`, `"group_total_price"`, `"sort_order"` |

**命名规则**：
- Swift 属性使用 camelCase（`fullName`, `totalAmount`）
- CKRecord 键名使用 snake_case（`"full_name"`, `"total_amount"`）
- 枚举值在 CKRecord 中存储为 String（`"ESTIMATE"` / `"QUOTATION"`）
- 布尔值在 CKRecord 中存储为 Int（0/1）或 Bool，以 DATABASE.md §一 各表定义为准

### 3.9 CKRecord 转换通用约定

```swift
// init(record:) 中：
// - 用 record["fieldName"] 读取自定义字段
// - createdAt 读取 record.creationDate
// - updatedAt 读取 record.modificationDate
//   - **例外：Version.updatedAt 为计算属性（恒等于 createdAt），不在 init(record:) 中读取 modificationDate**
// - 字段缺失时使用默认值（String→"", Int→0, Decimal→.zero, Optional→nil）
// - 类型不匹配的关键字段（如 id）→ fatalError

// toRecord() 中：
// - 不写入 id（使用 CKRecord.ID(recordName: id.uuidString) 在调用处创建）
// - 不写入 createdAt / updatedAt（CloudKit 服务端自动维护）
//   - **例外：Version.updatedAt 为计算属性，不在 toRecord() 中写入**
// - 可选字段仅在非 nil 时写入
```

---

## 四、DataService 接口定义（Agent B 实现，Agent C 调用）

> Agent B 必须严格按以下方法签名实现。Agent C 依赖这些签名进行编码，不得偏离。

### 4.1 DataService Actor 主入口

```swift
import CloudKit

actor DataService {
    static let shared = DataService()

    let accountService: AccountService
    let channelService: ChannelService
    let projectService: ProjectService
    let versionService: VersionService
    let searchService: SearchService

    private let container: CKContainer
    private let database: CKDatabase

    private init() {
        self.container = CKContainer.default()
        self.database = container.privateCloudDatabase
        self.accountService = AccountService(database: database)
        self.channelService = ChannelService(database: database)
        self.projectService = ProjectService(database: database)
        self.versionService = VersionService(database: database)
        self.searchService = SearchService(database: database)
    }
}
```

### 4.2 AccountService

```swift
actor AccountService {
    private let database: CKDatabase

    init(database: CKDatabase)

    // 创建客户，返回新 Account。重名时抛出 AccountError.duplicateName
    func createAccount(fullName: String, shortName: String) async throws -> Account

    // 编辑客户，返回更新后 Account。重名时抛出 AccountError.duplicateName
    func updateAccount(id: UUID, fullName: String, shortName: String) async throws -> Account

    // 删除客户。有未归档项目引用时抛出 AccountError.hasProjectReference
    func deleteAccount(id: UUID) async throws

    // 查询客户列表（模糊搜索 fullName/shortName，search 为空时返回全部）
    func fetchAccounts(search: String = "") async throws -> [Account]

    // 查询单个客户
    func fetchAccount(id: UUID) async throws -> Account
}

enum AccountError: Error, LocalizedError {
    case duplicateName
    case hasProjectReference

    var errorDescription: String? {
        switch self {
        case .duplicateName: return "客户已存在"
        case .hasProjectReference: return "该客户已关联项目，无法删除"
        }
    }
}
```

### 4.3 ChannelService

```swift
actor ChannelService {
    private let database: CKDatabase

    init(database: CKDatabase)

    // 创建渠道，重名时抛出 ChannelError.duplicateName
    func createChannel(name: String) async throws -> Channel

    // 编辑渠道，重名时抛出 ChannelError.duplicateName
    func updateChannel(id: UUID, name: String) async throws -> Channel

    // 删除渠道。有未归档 projectChannel 引用时抛出 ChannelError.hasProjectReference
    func deleteChannel(id: UUID) async throws

    // 查询渠道列表
    func fetchChannels(search: String = "") async throws -> [Channel]

    // 查询单个渠道
    func fetchChannel(id: UUID) async throws -> Channel

    // 按名称查找（忽略大小写+去空格），不存在返回 nil
    func findChannel(name: String) async throws -> Channel?

    // 查找或创建渠道（客户端尽力而为的查找或创建，用于 Excel 导入等场景。
    // 注意：由于查询和创建之间有网络往返，无法实现真正的服务端原子性）
    func findOrCreateChannel(name: String) async throws -> Channel
}

enum ChannelError: Error, LocalizedError {
    case duplicateName
    case hasProjectReference

    var errorDescription: String? {
        switch self {
        case .duplicateName: return "渠道已存在"
        case .hasProjectReference: return "该渠道已关联项目，无法删除"
        }
    }
}
```

### 4.4 ProjectService

```swift
actor ProjectService {
    private let database: CKDatabase

    init(database: CKDatabase)

    // 创建项目。项目名冲突（仅未归档）时抛出 ProjectError.duplicateName
    // customerId 非 nil 时立即绑定，为 nil 时 customerText 作为模糊文本
    func createProject(name: String, customerId: UUID?, customerText: String?,
                       channelId: UUID) async throws -> Project

    // 更新项目名。冲突时抛出 ProjectError.duplicateName
    func updateProjectName(id: UUID, newName: String) async throws -> Project

    // 绑定正式客户（模糊→确定，单向不可逆）
    func bindCustomer(projectId: UUID, customerId: UUID) async throws -> Project

    // 新增项目-渠道关联（追加，不可删除已有）
    func addProjectChannel(projectId: UUID, channelId: UUID) async throws -> ProjectChannel

    // 归档项目：二次确认在 ViewModel 层。执行 is_archived=true + 快照字段
    func archiveProject(id: UUID) async throws -> Project

    // 查询单个项目（含关联信息）
    func fetchProject(id: UUID) async throws -> Project

    // 查询项目列表（支持按归档/客户过滤）
    func fetchProjects(isArchived: Bool = false, customerId: UUID? = nil) async throws -> [Project]

    // 查询项目的所有渠道关联
    func fetchProjectChannels(projectId: UUID) async throws -> [ProjectChannel]

    // 强制更换项目绑定的正式客户（仅 Excel 导入场景，需在 ViewModel 层完成二次确认后才调用）
    func rebindCustomer(projectId: UUID, newCustomerId: UUID) async throws -> Project
}

enum ProjectError: Error, LocalizedError {
    case duplicateName
    case customerAlreadyBound    // 已绑定客户，不可退回模糊状态
    case projectArchived         // 归档项目不可修改

    var errorDescription: String? {
        switch self {
        case .duplicateName: return "该项目名已被占用"
        case .customerAlreadyBound: return "该项目已绑定正式客户，无法更改为模糊客户，请重新选择客户"
        case .projectArchived: return "归档项目不可修改"
        }
    }
}
```

### 4.5 VersionService

```swift
actor VersionService {
    private let database: CKDatabase

    init(database: CKDatabase)

    // 追加模糊报价（两端可用）。totalAmount 不可为空或 0
    func addEstimate(projectChannelId: UUID, amount: Decimal,
                     notes: String?) async throws -> Version

    // 创建精确报价（仅 macOS，含产品明细+附件+单号/日期）
    // items 允许为空数组（仅有总金额无明细的 Excel 也可导入）
    // 内部使用 CKModifyRecordsOperation(isAtomic: true) 原子批量写入 Version + QuotationItems
    func addQuotation(projectChannelId: UUID, totalAmount: Decimal,
                      notes: String?, attachmentPath: String?,
                      quotationNumber: String?, quotationDate: String?,
                      items: [QuotationItemInput]) async throws -> Version

    // 查询版本列表，排序 (createdAt ASC, id ASC)
    func fetchVersions(projectChannelId: UUID) async throws -> [Version]

    // 查询精确报价明细（含主产品/子项层级，按 sortOrder 排序）
    func fetchQuotationItems(versionId: UUID) async throws -> [QuotationItem]
}

// 产品明细输入（不含 versionId，由 addQuotation 内部分配）
// 注意：createdAt 由 CloudKit 服务端自动设置，不在输入中提供
struct QuotationItemInput {
    let id: UUID                   // 预生成的 UUID（主产品行作为子项的 parentItemId 引用目标）
    let parentItemId: UUID?        // 父级主产品行的预生成 UUID（子项用），nil 为主产品
    let productName: String?
    let specification: String?
    let description: String?
    let unit: String?
    let unitPrice: Decimal
    let quantity: Decimal
    let totalPrice: Decimal
    let groupTotalPrice: Decimal?
    let remark: String?
    let sortOrder: Int
}
```

### 4.6 SearchService

```swift
actor SearchService {
    private let database: CKDatabase

    init(database: CKDatabase)

    // 全局搜索（仅未归档数据），返回分组结果
    func search(query: String) async throws -> SearchResult

    // 归档项目独立搜索
    func searchArchive(query: String) async throws -> [Project]
}

struct SearchResult {
    var customerGroup: [CustomerSearchItem]   // 按客户分组
    var projectGroup: [ProjectSearchItem]     // 按项目分组
    var channelGroup: [ChannelSearchItem]     // 按渠道分组
}

struct CustomerSearchItem: Identifiable {
    let id: UUID
    let account: Account
    let matchType: SearchMatchType
    let relatedProjectCount: Int      // 未归档项目数
}

struct ProjectSearchItem: Identifiable {
    let id: UUID
    let project: Project
    let matchType: SearchMatchType
    let versionCount: Int            // 报价版本数
    let customerName: String         // 关联客户名（模糊项目用 customerText）
}

struct ChannelSearchItem: Identifiable {
    let id: UUID
    let channel: Channel
    let matchType: SearchMatchType
    let relatedProjectCount: Int
}

enum SearchMatchType: Int, Comparable {
    case exact = 0       // 精确匹配
    case prefix = 1      // 前缀匹配
    case contains = 2    // 中间包含匹配
}
```

---

## 五、ViewModel 接口定义（Agent C 实现，Agent D-H 调用）

> Agent C 必须严格按以下 ViewModel 类型、属性和方法签名实现。所有 ViewModel 使用 `@Observable` 宏。

### 5.1 CustomerListViewModel

```swift
@Observable
final class CustomerListViewModel {
    // 状态属性
    var accounts: [Account] = []
    var searchText: String = ""
    var isLoading: Bool = false
    var errorMessage: String?

    // 操作
    func loadAccounts() async
    func createAccount(fullName: String, shortName: String) async -> Bool  // 成功 true
    func updateAccount(id: UUID, fullName: String, shortName: String) async -> Bool
    func deleteAccount(id: UUID) async -> Bool

    // 计算属性
    var filteredAccounts: [Account] { get }
}
```

### 5.2 ChannelListViewModel

```swift
@Observable
final class ChannelListViewModel {
    var channels: [Channel] = []
    var searchText: String = ""
    var isLoading: Bool = false
    var errorMessage: String?

    func loadChannels() async
    func createChannel(name: String) async -> Bool
    func updateChannel(id: UUID, name: String) async -> Bool
    func deleteChannel(id: UUID) async -> Bool

    var filteredChannels: [Channel] { get }
}
```

### 5.3 ProjectListViewModel

```swift
@Observable
final class ProjectListViewModel {
    // 状态属性
    var projects: [Project] = []
    var isLoading: Bool = false
    var errorMessage: String?

    // 操作
    func loadProjects(isArchived: Bool = false, customerId: UUID? = nil) async

    // 计算属性
    var activeProjects: [Project] { get }      // 未归档项目
    var archivedProjectCount: Int { get }
}
```

### 5.4 ProjectViewModel

```swift
@Observable
final class ProjectViewModel {
    // 状态
    var project: Project?
    var projectChannels: [ProjectChannel] = []
    var versionsByChannel: [UUID: [Version]] = [:]  // projectChannelId → versions
    var isLoading: Bool = false
    var errorMessage: String?

    // 客户状态
    var isCustomerBound: Bool { get }        // customerId != nil
    var customerDisplayName: String { get }   // 客户全称或模糊文本

    // 操作
    func loadProject(id: UUID) async
    func createProject(name: String, customerId: UUID?, customerText: String?,
                       channelId: UUID) async -> Bool
    func updateProjectName(_ newName: String) async -> Bool
    func bindCustomer(_ customerId: UUID) async -> Bool
    func addChannel(_ channelId: UUID) async -> Bool
    func archiveProject() async -> Bool  // 内部先弹确认
    var showArchiveConfirmation: Bool { get set }  // 确认弹窗状态
}
```

### 5.5 QuoteViewModel

```swift
@Observable
final class QuoteViewModel {
    var versions: [Version] = []
    var quotationItems: [UUID: [QuotationItem]] = [:]  // versionId → items
    var isLoading: Bool = false
    var errorMessage: String?

    func loadVersions(projectChannelId: UUID) async
    func addEstimate(totalAmount: Decimal, notes: String?) async -> Bool
    func loadQuotationDetail(versionId: UUID) async  // 加载产品明细

    // 排序后的版本列表（createdAt ASC, id ASC）
    var sortedVersions: [Version] { get }
}
```

### 5.6 ExcelImportViewModel（仅 macOS）

```swift
#if os(macOS)
@Observable
final class ExcelImportViewModel {
    // 解析状态
    var parseResult: ExcelParseResult?
    var isParsing: Bool = false
    var parseErrorMessage: String?

    // 编辑界面绑定字段
    var selectedProject: Project?          // 选中的候选项目
    var projectName: String = ""
    var customerName: String = ""          // 用户可编辑
    var selectedCustomer: Account?         // 选择正式客户时为非 nil
    var channelName: String = ""           // 用户可编辑
    var notes: String = ""

    // 候选列表
    var candidateProjects: [Project] = []

    // UI 辅助
    var showCustomerConflictWarning: Bool = false  // 红色提示
    var conflictWarningText: String = ""
    var showConfirmReplaceCustomer: Bool = false   // 客户更换确认弹窗
    var showSaveError: Bool = false
    var saveErrorMessage: String = ""

    // 操作
    func onFileDropped(url: URL) async                // 触发解析
    func selectCandidate(_ project: Project)          // 选择候选项目
    func clearCandidate()                             // 进入新建模式
    func save() async -> Bool                         // 5 步保存，成功 true
    func cancel()                                     // 放弃导入

    // 只读数据（来自解析结果）
    var productItems: [ParsedProductItem] { get }
    var totalAmount: Decimal { get }
    var originalFilename: String { get }
    var quotationNumber: String? { get }
    var quotationDate: String? { get }
}
#endif
```

### 5.7 SearchViewModel

```swift
@Observable
final class SearchViewModel {
    var query: String = ""
    var searchResult: SearchResult?
    var isLoading: Bool = false
    var errorMessage: String?

    func performSearch() async

    // 分组展开/折叠
    var expandedCustomerGroup: Bool = true
    var expandedProjectGroup: Bool = true
    var expandedChannelGroup: Bool = true
    var customerGroupLimit: Int = 20
    var projectGroupLimit: Int = 20
    var channelGroupLimit: Int = 20
}
```

### 5.8 ArchiveViewModel

```swift
@Observable
final class ArchiveViewModel {
    var archivedProjects: [Project] = []
    var searchQuery: String = ""
    var isLoading: Bool = false
    var errorMessage: String?

    func loadArchivedProjects() async

    // 搜索（仅按项目名）
    func search() async

    var filteredProjects: [Project] { get }
}
```

---

## 六、Excel 解析接口定义（Agent G 实现）

```swift
#if os(macOS)

// MARK: - Excel 类型枚举（仅 macOS，由 Agent G 在 ExcelParser/ExcelFormatTypes.swift 实现）
enum ExcelType: String, Codable {
    case productQuotation   // A 类 — 产品报价单
    case serviceRenewal     // B 类 — 服务续费报价单
}

// MARK: - 解析输入/输出
struct ExcelParseResult {
    let excelType: ExcelType
    let originalFilename: String
    let customerName: String?          // 从 Excel 提取，可为 nil
    let channelName: String?           // 报价对象，可为 nil
    let projectName: String?           // 从文件名推测，可为 nil
    let totalAmount: Decimal           // 含税总报价
    let quotationNumber: String?       // 报价单号
    let quotationDate: String?         // 报价日期
    let presignDate: String?           // 预签日期（不持久化到数据库，仅用于 UI 展示）
    let serviceItems: [ParseServiceItem]?  // B 类服务续费项（不持久化到数据库，仅用于 UI 展示）
    let productItems: [ParsedProductItem]
    let warnings: [String]
}

// B 类服务续费项（仅用于 UI 展示，不持久化）
struct ParseServiceItem {
    let description: String
    let period: String?
    let amount: Decimal?
}

struct ParsedProductItem {
    let seq: Int?
    let productName: String?
    let specification: String?
    let description: String
    let quantity: Decimal
    let unit: String
    let unitPrice: Decimal
    let totalPrice: Decimal
    let groupTotalPrice: Decimal?
    let remark: String?
    let isSubItem: Bool
    let parentItemId: UUID?          // 归属主产品的预生成 UUID（子项用），主产品为 nil
}

// MARK: - 解析引擎
final class ExcelParser {
    // 解析 Excel 文件，返回 ParseResult；失败抛出 ExcelParseError
    static func parse(fileURL: URL) throws -> ExcelParseResult
}

enum ExcelParseError: Error, LocalizedError {
    case invalidFormat          // 非 .xlsx 或无法解析
    case missingTotalAmount     // 总金额缺失
    case fileProtected          // 文件受保护

    var errorDescription: String? {
        switch self {
        case .invalidFormat:
            return "无法解析此文件，请确认文件格式为 .xlsx"
        case .missingTotalAmount:
            return "总金额缺失，无法导入"
        case .fileProtected:
            return "文件受保护，无法读取"
        }
    }
}

#endif
```

---

## 七、目录结构（强制执行）

```
QuoteLog/QuoteLog/
├── Models/
│   ├── Account.swift
│   ├── Channel.swift
│   ├── Project.swift
│   ├── ProjectChannel.swift
│   ├── Version.swift
│   └── QuotationItem.swift
├── DataService/
│   ├── DataService.swift
│   ├── AccountService.swift
│   ├── ChannelService.swift
│   ├── ProjectService.swift
│   ├── VersionService.swift
│   └── SearchService.swift
├── ViewModels/
│   ├── CustomerListViewModel.swift
│   ├── ChannelListViewModel.swift
│   ├── ProjectListViewModel.swift
│   ├── ProjectViewModel.swift
│   ├── QuoteViewModel.swift
│   ├── SearchViewModel.swift
│   ├── ArchiveViewModel.swift
│   └── ExcelImportViewModel.swift   # 仅 macOS target
├── Views/
│   ├── Customers/
│   │   ├── CustomerListView.swift
│   │   ├── CustomerEditView.swift
│   │   └── CustomerRowView.swift
│   ├── Channels/
│   │   ├── ChannelListView.swift
│   │   ├── ChannelEditView.swift
│   │   └── ChannelRowView.swift
│   ├── Projects/
│   │   ├── ProjectListView.swift
│   │   ├── ProjectDetailView.swift
│   │   ├── ProjectEditView.swift
│   │   └── ProjectCreateView.swift
│   ├── Quotes/
│   │   ├── VersionListView.swift
│   │   ├── EstimateAddView.swift
│   │   └── QuotationDetailView.swift
│   ├── Search/
│   │   ├── SearchView.swift
│   │   └── SearchResultView.swift
│   ├── Archive/
│   │   ├── ArchiveListView.swift
│   │   └── ArchiveDetailView.swift
│   ├── Excel/                         # 仅 macOS target
│   │   ├── ExcelImportView.swift
│   │   ├── CandidateSelectionView.swift
│   │   └── ExcelEditView.swift
│   └── Components/
│       ├── SearchDropdownSelector.swift
│       ├── AmountInputField.swift
│       ├── ConfirmDialog.swift
│       └── ErrorToast.swift
├── ExcelParser/                       # 仅 macOS target
│   ├── ExcelParser.swift
│   └── ExcelFormatTypes.swift
├── Extensions/
│   └── String+Cleanup.swift           # 去空格、忽略大小写比较等
├── QuoteLogApp.swift
└── ContentView.swift
```

---

## 八、统一错误处理约定

### 8.1 错误分层

| 层级 | 错误处理 | 示例 |
|------|---------|------|
| DataService | 抛出 typed Error enum（见 §四） | `AccountError.duplicateName` |
| ViewModel | catch DataService error → 设置 `errorMessage` 属性 | `errorMessage = error.localizedDescription` |
| View | 观察 ViewModel.errorMessage → 展示 toast/alert | `.alert(vm.errorMessage)` |

### 8.2 错误数据类型

所有 DataService 错误使用 LocalizedError 协议，提供用户可直接展示的中文 `errorDescription`。

### 8.3 日志规范

```swift
import os.log

// 全局 logger
let logger = Logger(subsystem: "com.quotelog", category: "general")

// 使用方式
logger.info("创建客户成功: \(account.fullName)")
logger.warning("CKRecord 字段缺失: \(fieldName)，使用默认值")
logger.error("CloudKit 写入失败: \(error.localizedDescription)")
```

- **info**：正常操作（创建/更新/删除成功）
- **warning**：可恢复异常（字段缺失使用默认值、唯一性校验失败）
- **error**：不可恢复异常（CloudKit 网络错误、数据损坏）

### 8.4 CloudKit 系统错误映射

所有 `CKError` 在 DataService 层统一转换为用户可读的中文消息。每个 Service 的 Error 类型（如 `AccountError`）仅覆盖应用级错误，CloudKit 基础设施错误通过共享扩展统一处理：

```swift
extension CKError {
    var userFacingMessage: String {
        switch self.code {
        case .networkUnavailable, .networkFailure:
            return "网络连接不可用，请检查网络设置"
        case .quotaExceeded:
            return "iCloud 存储空间不足，请清理后重试"
        case .requestRateLimited:
            return "操作过于频繁，请稍后重试"
        case .serverRecordChanged:
            return "数据已在其他设备修改，请刷新后重试"
        case .serviceUnavailable, .zoneBusy:
            return "服务暂时不可用，请稍后重试"
        case .notAuthenticated:
            return "iCloud 账户未登录，请在系统设置中登录"
        default:
            return "操作失败，请重试（错误码：\(self.code.rawValue)）"
        }
    }
}
```

**分层约定**：DataService 层 catch `CKError` → 记录 error 日志 → 将 `userFacingMessage` 作为 `LocalizedError.errorDescription` 向上抛出。ViewModel 层仅消费 `errorDescription`，不直接接触 `CKError`。

---

## 九、平台差异化约定

### 9.1 条件编译

```swift
#if os(macOS)
// macOS 专属
#endif

#if os(iOS)
// iOS 专属
#endif
```

**禁止**使用 `#available(iOS)` / `#available(macOS)` 做平台分支（那是 OS 版本检查，非编译时分支）。

### 9.2 Target Membership

- Model/DataService/ViewModel 文件：**双 target**（macOS + iOS）
- ExcelParser/ 目录：**仅 macOS target**
- ExcelImportViewModel.swift：**仅 macOS target**
- Views/Excel/ 目录：**仅 macOS target**
- 其他 Views：**双 target**

---

## 十、Git 分支约定

| Agent | 分支名 | 基于 |
|-------|--------|------|
| Agent A | `feature/m1-models` | `main` |
| Agent B | `feature/m2-dataservice` | `feature/m1-models` |
| Agent C | `feature/m3-viewmodels` | `feature/m2-dataservice` |
| Agent D | `feature/m4-m5-customers-channels` | `feature/m3-viewmodels` |
| Agent E | `feature/m6-projects` | `feature/m3-viewmodels` |
| Agent F | `feature/m7-quotes` | `feature/m3-viewmodels` |
| Agent G | `feature/m8-excel-import` | `feature/m3-viewmodels` |
| Agent H | `feature/m9-m10-search-archive` | `feature/m3-viewmodels` |
| Agent I | `feature/m11-shared-components` | `main` |

---

## 十一、禁止事项（全 Agent 通用）

1. ❌ 在 View 中直接调用 CloudKit API
2. ❌ 使用 Combine（统一 async/await）
3. ❌ 使用 `Date()` 生成时间戳
4. ❌ 在 View 中编写业务逻辑判断
5. ❌ 修改本文档定义的接口签名而不先更新本文档（注意：修改已有接口逻辑前须按 CLAUDE.md §0.4 暂停并等待用户确认；仅新增接口定义可自助追加到本文档）
6. ❌ 不经 BuildProject 验证就声称完成
7. ❌ 对版本记录提供编辑或删除功能
8. ❌ 在 iOS target 中编译 ExcelParser/Excel 相关代码
9. ❌ 使用 `#available` 做编译时平台分支
10. ❌ 偏离本文档定义的目录结构和文件命名

---

## 十二、变更记录

| 日期 | 版本 | 变更摘要 | 来源 |
|------|------|---------|------|
| 2026-05-29 | v1.1 | §3.8 新增 snake_case 字段命名表；§3.9 新增 Version.updatedAt 例外说明；§4.5 QuotationItemInput 新增 `id: UUID`、`isAtomic` 标注；§6 ExcelParseResult 与 EXCEL_PARSING.md 对齐；§8.4 新增 CKError 用户消息映射表；§11 治理条款与 CLAUDE.md §0.4 对齐 | 7 轮审查修复 |
| 2026-05-28 | v1.0 | 初始版本：6 Model 类型 + 23 DataService 方法签名 + 8 ViewModel 接口 + Excel 解析接口 + 错误类型定义 + 目录结构 | 项目架构初始定义 |

---

> **文档维护**：本文档是协同开发的唯一真相来源。接口变更必须经由全体 Agent 同步，先修订本文档再动代码。变更日志同步记录于此表和 `docs/DEV_MAP.md`。
