# Agent B — DataService 层 (M2) 开发提示词

> **目标**：实现全部 DataService Actor，封装所有 CloudKit CRUD 操作，提供线程安全的数据访问接口。

---

## 1. 要实现的功能

实现 QuoteLog 的**全部数据访问层**。封装 CloudKit Private Database 的所有 CRUD 操作，提供类型安全的 async/await 接口给 ViewModel 层调用。

### 具体交付物

| 文件 | 内容 |
|------|------|
| `DataService/DataService.swift` | Actor 主入口，初始化 CKContainer/CKDatabase 和各子 Service |
| `DataService/AccountService.swift` | 客户 CRUD + 唯一性校验（忽略大小写+去空格） |
| `DataService/ChannelService.swift` | 渠道 CRUD + 唯一性校验 + 查找或创建 |
| `DataService/ProjectService.swift` | 项目 CRUD + 客户绑定状态机 + 归档快照逻辑 |
| `DataService/VersionService.swift` | 版本只增不删 + 排序 + ESTIMATE/QUOTATION 区分 |
| `DataService/SearchService.swift` | 全局搜索（三级排序分组）+ 归档搜索 |
| `Extensions/String+Cleanup.swift` | String 扩展（去空格、忽略大小写比较等工具方法） |

所有 Service 文件必须同时加入 macOS 和 iOS 双 target。

---

## 2. 开发前必读文档

按照以下顺序阅读（不可跳过）：

1. **`docs/COLLABORATION.md`** — 全文。§三 提供你依赖的 Model 类型定义；§四 定义了你必须严格实现的所有方法签名和 Error 类型。
2. **`docs/DATABASE.md`** — 全文。§一 表结构、约束和语义是 CloudKit 查询的依据；§三 关键设计决策（时间戳策略、唯一性校验、归档快照）；§四 CK 映射约定。
3. **`docs/RULES.md`** — C1-C6（客户）、CH1-CH5（渠道）、P1-P9（项目）、V1-V6（版本）、S1-S8（搜索）。逐条核对实现是否符合业务规则。
4. **`docs/FUNC_SPEC.md`** — §二 §2.6（5步保存的事务边界和策略），§六（搜索排序），§七（归档行为）。
5. **`docs/DESIGN.md`** — §三~§四 架构决策与业务规则速查。
6. **`docs/DEV_GUIDE.md`** — §三~§六（编码规范、平台差异、禁止事项）。
7. **`docs/acceptance/M2_dataservice.md`** — 逐项自检清单，全部 ✅ 方可提交。
8. **`docs/DEV_MAP.md`** — 确认文件路径、方法索引表对齐。

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。完整接口定义以 `docs/COLLABORATION.md` §四 为准。若摘要与 COLLABORATION.md 冲突，以 COLLABORATION.md 为准。

**严格按 `docs/COLLABORATION.md` §四「DataService 接口定义」中的方法签名实现**。关键约束：

### AccountService
- `createAccount`：全称/简称去首尾空格后忽略大小写比对现有记录，冲突→`AccountError.duplicateName`
- `deleteAccount`：查询 `projects.customerId`（仅 `isArchived==false`），有引用→`AccountError.hasProjectReference`

### ChannelService
- `createChannel`：名称去空格忽略大小写唯一性校验，冲突→`ChannelError.duplicateName`
- `findChannel(name:)`：按名称精确匹配（忽略大小写+去空格），返回值或 nil

### ProjectService
- `createProject`：项目名仅检查未归档项目；客户必填（可选正式客户(customerId)或模糊文本(customerText)，不可两者皆空）
- `bindCustomer`：仅当 `customerId==nil` 时可执行，已绑定→`ProjectError.customerAlreadyBound`
- `archiveProject`：设置 `isArchived=true` + 写入快照字段（当前客户全称/简称到 `archivedCustomerName`/`archivedCustomerShort`，当前渠道名到关联 project_channel 的 `archivedChannelName`）
- `addProjectChannel`：独立方法，仅追加不删除（P5）

### VersionService
- `addEstimate`：创建 `VersionType.estimate`，totalAmount 不可为空或零
- `addQuotation`：创建 `VersionType.quotation` + 原子批量写入 `quotation_items`（使用 `CKModifyRecordsOperation`）
- 版本创建后不可编辑/删除
- 排序 `(createdAt ASC, id ASC)`

### SearchService
- 模糊匹配（前缀/包含，不区分大小写），排除 `customerText` 和 `isArchived==true`
- 三级排序：①匹配精度 ②业务活跃度 ③updatedAt 倒序
- 归档搜索仅按项目名

### 数据写入策略
- **所有写操作使用 `CKModifyRecordsOperation` 批量原子写入，必须设置 `isAtomic = true`**
- CloudKit 操作限制：单次最多 400 条记录，总大小不超过 2MB。大量产品明细分批写入
- 失败重试：指数退避最多 3 次（首次延迟 1s，后续翻倍）
- `CKRecord.creationDate` / `CKRecord.modificationDate` 由 CloudKit 服务端自动设置，`toRecord()` 不写入这些字段
- 完成回调中从返回的 `CKRecord` 读取服务端时间戳更新本地 Model

---

## 4. 开发分支与流程

1. **创建分支**：从 `feature/m1-models`（等待 Agent A 合并后）创建 `feature/m2-dataservice`
2. **开发实现**：按 `docs/COLLABORATION.md` §四 实现所有 Service
3. **自检验收**：按 `docs/acceptance/M2_dataservice.md` 逐项自检，每项 ✅
4. **编译验证**：执行 `BuildProject`，确保 macOS 和 iOS target 均编译通过
5. **文档同步**：按 `CLAUDE.md §0.3` 审视变更，同步更新 `docs/DATABASE.md` 和 DEV_MAP.md
6. **提交合并**：编译通过后方可提交 PR 合并

---

## 5. 必须遵守的约束

- **技术栈**：Swift 5.9+，Swift Actor，async/await，CloudKit。**禁止 Combine**
- **接口一致性**：方法签名、Error 类型、返回值类型必须与 COLLABORATION.md §四 完全一致
- **时间戳**：全部取自 `CKRecord.creationDate` / `CKRecord.modificationDate`，**禁止** `Date()`
- **并发安全**：Actor 保证线程安全，所有 CloudKit 操作使用 async/await
- **唯一性校验**：客户端"尽力而为"（忽略大小写+去首尾空格），单用户低频可接受
- **事务策略**：Excel 导入相关的 5 步保存（在 Agent C 的 ViewModel 中编排），DataService 层面每个方法独立原子。批量写入使用 `CKModifyRecordsOperation`
- **代码风格**：4 空格缩进，单一类型单一文件，使用 `// MARK: -` 分组
- **错误类型**：使用 COLLABORATION.md 定义的 Error enum + LocalizedError，提供中文 errorDescription
- **日志**：使用 `os.Logger`，子系统 `com.quotelog`
- **平台支持**：所有文件双 target（macOS + iOS）
- **禁止**：在 ViewModel/View 层代码中使用 CloudKit 直接操作；使用 Combine；修改已定义的接口签名
