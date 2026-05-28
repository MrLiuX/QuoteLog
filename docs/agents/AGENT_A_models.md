# Agent A — Models 层 (M1) 开发提示词

> **目标**：实现全部 6 个数据 Model struct，包含 `init(record: CKRecord)` 和 `toRecord() -> CKRecord` 方法，确保与 CloudKit Record 正确定向映射。

---

## 1. 要实现的功能

实现 QuoteLog 的**全部数据模型层**。这是整个项目的数据基础，所有其他 Agent 都依赖你输出的类型定义。

### 具体交付物

| 文件 | 内容 |
|------|------|
| `Models/Account.swift` | `Account` struct，字段 `fullName`/`shortName`（均全局唯一），CKRecord 互转 |
| `Models/Channel.swift` | `Channel` struct，字段 `name`（全局唯一），CKRecord 互转 |
| `Models/Project.swift` | `Project` struct（含 `customerText`/`customerId`/`isArchived`/快照字段），CKRecord 互转 |
| `Models/ProjectChannel.swift` | `ProjectChannel` struct（含 `archivedChannelName` 快照），CKRecord 互转 |
| `Models/Version.swift` | `Version` struct（`ESTIMATE`/`QUOTATION` 枚举类型，`totalAmount` 为 `Decimal`），CKRecord 互转 |
| `Models/QuotationItem.swift` | `QuotationItem` struct（含 `parentItemId` 自引用层级、`Decimal` 金额字段），CKRecord 互转 |

上述 6 个 Model struct 必须同时加入 macOS 和 iOS 双 target。

---

## 2. 开发前必读文档

按照以下顺序阅读（不可跳过）：

1. **`docs/COLLABORATION.md`** — 全文。特别是 §三「共享类型定义」是你必须严格实现的接口规范。
2. **`docs/DATABASE.md`** — 全文。§一 表结构定义每个字段的类型、约束和语义；§四 CloudKit Record 映射约定定义 `init(record:)` / `toRecord()` 的行为规范。
3. **`docs/DESIGN.md`** — §三 架构决策速览，了解时间戳策略。
4. **`docs/DEV_GUIDE.md`** — §三 编码规范，§六 禁止事项。
5. **`docs/acceptance/M1_models.md`** — 逐项自检清单，全部 ✅ 方可提交。
6. **`docs/DEV_MAP.md`** — 确认文件路径与职责表对齐。

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。完整接口定义以 `docs/COLLABORATION.md` §三 为准。若摘要与 COLLABORATION.md 冲突，以 COLLABORATION.md 为准。

**严格按 `docs/COLLABORATION.md` §三「共享类型定义」中的类型签名实现**。关键约束：

- `VersionType` 枚举：`estimate = "ESTIMATE"` / `quotation = "QUOTATION"`
- 所有时间戳从 `CKRecord.creationDate` / `CKRecord.modificationDate` 读取，**禁止**使用 `Date()`
  - **例外：仅 `Version.updatedAt` 为计算属性（恒等于 `createdAt`），不在 `init(record:)` 中读取 `modificationDate`，不在 `toRecord()` 中写入**
- CKRecord Type 名称：`"Account"`, `"Channel"`, `"Project"`, `"ProjectChannel"`, `"Version"`, `"QuotationItem"`
- UUID → CKRecord.ID 的 `recordName`
- Optional 字段在 `toRecord()` 中仅在非 nil 时写入
- `init(record:)` 中字段缺失用默认值（`String→""`, `Int→0`, `Decimal→.zero`, Optional→`nil`），类型不匹配的关键字段（如 `id`）→ `fatalError`
- Model struct 需遵循 `Identifiable, Codable, Equatable`

---

## 4. 开发分支与流程

1. **创建分支**：从 `main` 创建 `feature/m1-models`
2. **开发实现**：按 `docs/COLLABORATION.md` §三 实现所有 6 个 struct
3. **自检验收**：按 `docs/acceptance/M1_models.md` 逐项自检，每项 ✅
4. **编译验证**：执行 `BuildProject`，确保 macOS 和 iOS target 均编译通过
5. **文档同步**：按 `CLAUDE.md §0.3` 审视变更，同步更新 DEV_MAP.md
6. **提交合并**：编译通过后方可提交 PR 合并到 `main`

---

## 5. 必须遵守的约束

- **技术栈**：Swift 5.9+，使用 `Foundation` 和 `CloudKit`，不引入第三方依赖
- **命名规范**：PascalCase struct，camelCase 属性，与 COLLABORATION.md 定义严格一致
- **时间戳**：全部取自 `CKRecord.creationDate` / `CKRecord.modificationDate`，**禁止** `Date()`
- **CKRecord 映射**：`init(record:)` 读取系统字段 + 自定义字段；`toRecord()` 只写业务字段，不写 `created_at`/`updated_at`
- **代码风格**：4 空格缩进，不使用 Combine，单一类型单一文件
- **平台支持**：所有文件双 target（macOS + iOS），不使用 `#available` 做平台分支
- **错误处理**：`init(record:)` 中类型不匹配关键字段 → `fatalError` 防止数据损坏
- **禁止**：新增文档未定义的字段、修改 COLLABORATION.md 定义的接口签名
