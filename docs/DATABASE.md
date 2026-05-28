# QuoteLog 数据库设计文档

> 本文档定义所有表结构、字段约束、表间关联和关键设计决策。编写数据层代码前必须查阅本文档。

---

## 一、表结构

### 1.1 正式客户表 `accounts`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | UUID | PK | 主键 |
| `full_name` | String | 非空 | 客户全称 |
| `short_name` | String | 非空 | 客户简称 |
| `created_at` | Date | 非空 | 创建时间（取自 `CKRecord.creationDate` 系统字段，CloudKit 自动维护） |
| `updated_at` | Date | 非空 | 最后修改时间（取自 `CKRecord.modificationDate` 系统字段，CloudKit 自动维护） |

**唯一性约束**：
- `full_name`：全局唯一（忽略大小写，去首尾空格）
- `short_name`：全局唯一（同规则）
- 校验策略："尽力而为"（客户端校验），单用户低频操作，离线不建客户

### 1.2 渠道表 `channels`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | UUID | PK | 主键 |
| `name` | String | 非空 | 渠道名称 |
| `created_at` | Date | 非空 | 创建时间（取自 `CKRecord.creationDate` 系统字段，CloudKit 自动维护） |
| `updated_at` | Date | 非空 | 最后修改时间（取自 `CKRecord.modificationDate` 系统字段，CloudKit 自动维护） |

**唯一性约束**：
- `name`：全局唯一（忽略大小写，去首尾空格）

### 1.3 项目表 `projects`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | UUID | PK | 主键 |
| `name` | String | 非空 | 项目名称 |
| `customer_text` | String | 可空 | 模糊客户文本，绑定正式客户后只读 |
| `customer_id` | UUID | 可空，FK → `accounts.id` | 绑定的正式客户 |
| `is_archived` | Bool | 非空，默认 `false` | 是否已归档 |
| `archived_customer_name` | String | 可空 | 归档时快照：客户全称 |
| `archived_customer_short` | String | 可空 | 归档时快照：客户简称 |
| `created_at` | Date | 非空 | 创建时间（取自 `CKRecord.creationDate` 系统字段，CloudKit 自动维护） |
| `updated_at` | Date | 非空 | 最后修改时间（取自 `CKRecord.modificationDate` 系统字段，CloudKit 自动维护） |

**唯一性约束**：
- `name`：全局唯一（**仅限未归档项目**，归档项目名可被新项目复用）

**语义约束**：
- `customer_id` 非空时 `customer_text` 只读（不可编辑）
- `customer_id` 为空时 `customer_text` 承载模糊客户文本
- `is_archived = true` 时，所有关联数据只读

**快照字段说明**：
- `archived_customer_name` / `archived_customer_short`：归档时从 `accounts` 表冗余写入。归档后即使原客户被删除，归档项目详情仍可展示完整客户名（数据自包含）
- 不归档时为 NULL

### 1.4 项目-渠道关联表 `project_channels`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | UUID | PK | 主键 |
| `project_id` | UUID | FK → `projects.id`，非空 | 所属项目 |
| `channel_id` | UUID | FK → `channels.id`，非空 | 关联渠道 |
| `archived_channel_name` | String | 可空 | 归档时快照：渠道名 |
| `created_at` | Date | 非空 | 创建时间（取自 `CKRecord.creationDate` 系统字段，CloudKit 自动维护） |

**唯一约束**：`(project_id, channel_id)` 组合唯一，即同一项目下不可重复关联同一渠道。

**快照字段说明**：
- `archived_channel_name`：归档时从 `channels` 表冗余写入
- 不归档时为 NULL

### 1.5 版本记录表 `versions`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | UUID | PK | 主键 |
| `project_channel_id` | UUID | FK → `project_channels.id`，非空 | 所属项目-渠道组合 |
| `type` | Enum | 非空 | `ESTIMATE`（模糊报价）/ `QUOTATION`（精确报价单） |
| `total_amount` | Decimal | 非空 | 总金额 |
| `notes` | Text | 可空 | 用户输入的备注 |
| `attachment_path` | String | 可空 | 原始 Excel 文件路径（仅 `QUOTATION` 有） |
| `quotation_number` | String | 可空 | 报价单号（从 Excel 元数据提取，格式 `YYYYMMDDNNNNN vN.N`）。仅 `QUOTATION` 类型有值 |
| `quotation_date` | String | 可空 | 报价日期（从 Excel 元数据提取）。仅 `QUOTATION` 类型有值 |
| `created_at` | Date | 非空 | 版本创建时间（取自 `CKRecord.creationDate` 系统字段，CloudKit 自动维护） |
| `updated_at` | Date | 非空 | 最后修改时间（取自 `CKRecord.modificationDate` 系统字段。版本只增不删，无更新操作，恒等于 `created_at`） |

**约束**：
- 版本创建后不可更新、不可删除（只增不删）
- `updated_at` 取自 `CKRecord.modificationDate`。因版本只增不删、从未更新，`modificationDate` 恒等于 `creationDate`
- 排序规则：`(created_at ASC, id ASC)`
- 所有时间戳使用 CloudKit 服务端时间（`CKRecord.creationDate` / `CKRecord.modificationDate`）

### 1.6 精确报价单明细表 `quotation_items`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | UUID | PK | 主键 |
| `version_id` | UUID | FK → `versions.id`，非空 | 关联版本 |
| `parent_item_id` | UUID | 可空，FK → `quotation_items.id` | 父级产品项。子项指向主产品行，主产品行为 NULL |
| `product_name` | String | 可空 | 产品名称（Excel B 列，如"超融合一体机"）。子项行为 NULL，此时以 `description` 作为标识 |
| `specification` | String | 可空 | 产品型号（Excel C 列，如 `aServer-X5-2305P`）。子项行为 NULL |
| `description` | String | 可空 | 产品说明（Excel D 列）。主产品行为硬件参数，子项行为子项描述（如"授权销售vKey"） |
| `unit` | String | 可空 | 单位（Excel F 列，如 台/套/个/年） |
| `unit_price` | Decimal | 非空 | 含税单价（Excel G 列） |
| `quantity` | Decimal | 非空 | 数量（Excel E 列） |
| `total_price` | Decimal | 非空 | 本行含税总价（Excel H 列）。直接取自 Excel 解析值，不重新计算 |
| `group_total_price` | Decimal | 可空 | 产品组含税总价（Excel I 列/K 列）。仅主产品行有值，子项行为 NULL |
| `remark` | String | 可空 | 产品备注（Excel J 列） |
| `sort_order` | Int | 默认 0 | 排序。主产品按序号排列，子项紧随其主产品 |
| `created_at` | Date | 非空 | 创建时间（取自 `CKRecord.creationDate` 系统字段，CloudKit 自动维护） |

**约束**：
- 仅当 `versions.type = QUOTATION` 时有关联记录
- `parent_item_id` 非空时，该行为子项，`product_name` 和 `specification` 为 NULL
- `total_price` 直接取自 Excel 解析值，不重新计算 `unit_price * quantity`
- `group_total_price` 仅主产品行（`parent_item_id` 为 NULL）有值
- 时间戳取自 `CKRecord.creationDate` 系统字段，CloudKit 自动维护
- 层级关系通过 `parent_item_id` 自引用实现，与 EXCEL_PARSING.md 定义的主产品/子项结构一致

---

## 二、实体关系图

```
accounts (1) ──< (0..n) projects          : customer_id
channels (1) ──< (0..n) project_channels   : channel_id
projects (1) ──< (0..n) project_channels   : project_id
project_channels (1) ──< (0..n) versions   : project_channel_id
versions (1) ──< (0..n) quotation_items    : version_id  (仅 type=QUOTATION)
quotation_items (1) ──< (0..n) quotation_items : parent_item_id  (主产品/子项层级)
```

### 级联规则

| 操作 | 级联行为 |
|------|----------|
| 删除客户 | 检查 `projects.customer_id` 引用（仅检查未归档项目）。有引用 → 禁止删除 |
| 删除渠道 | 检查 `project_channels.channel_id` 引用（仅检查未归档项目）。有引用 → 禁止删除 |
| 归档项目 | `is_archived = true`，写入快照字段。所有关联数据只读，**不级联删除** |
| 物理删项目 | 不提供此功能（仅归档） |
| 删除版本 | 不提供此功能（只增不删）。版本下的 quotation_items 随之不可访问 |
| 删除主产品行 | 不提供单独删除功能（版本只增不删，明细不可部分修改） |

---

## 三、关键设计决策

### 3.1 时间戳策略
- **所有时间戳使用 CloudKit 服务端时间**，客户端不从 `Date()` 取值
- 原因：跨设备排序一致性（各设备时钟可能不同步）
- `created_at`：记录创建时刻，取自 `CKRecord.creationDate`
- `updated_at`：记录最后修改时刻，取自 `CKRecord.modificationDate`

**实现方式**：
- `CKRecord.creationDate` 和 `CKRecord.modificationDate` 由 CloudKit 在服务端自动设置，**无需客户端写入**
- Model 的 `init(record:)` 中从 `record.creationDate` / `record.modificationDate` 读取时间戳
- `toRecord()` 中**不设置**时间戳字段（CloudKit 管理系统字段，客户端不覆盖）
- 使用 `CKModifyRecordsOperation` 批量保存，**必须设置 `operation.isAtomic = true`** 确保全部成功或全部失败。completion 返回的 `CKRecord` 已包含服务端时间戳，即可更新本地 Model
- 此方案天然支持原子批量写入：所有记录一次性提交，无需二次保存回填时间戳
- **CloudKit 操作限制**：`CKModifyRecordsOperation` 单次最多 400 条记录，总大小不超过 2MB。批量写入须检查记录数和负载大小
- **失败重试策略**：批量写入失败后使用指数退避重试（最多 3 次），首次重试延迟 1s，后续每次翻倍
- **禁止**使用 `Date()` 作为时间戳来源
- **禁止**在 `toRecord()` 中设置 `created_at` / `updated_at` 自定义字段（CloudKit 不维护自定义字段的自动时间戳）
- **内存准备期间的占位 Date**：Model 在 CloudKit 保存前构造时需要 Date 值，使用 `Date.distantPast` 作为占位符。保存成功后从返回的 `CKRecord` 读取服务端时间戳替换

### 3.2 归档快照自包含
- 归档时冗余写入客户名和渠道名到项目/渠道关联记录
- 好处：归档数据不依赖原客户/渠道记录，删除客户后归档项目仍完整可读
- 同时不阻止客户/渠道的删除（未归档项目引用仍是删除屏障）
- **FK 悬空说明**：删除渠道后已归档 `project_channels` 的 `channel_id` 成为悬空引用，此为设计内可接受行为——归档数据通过 `archived_channel_name` 快照自包含，不依赖原渠道记录的完整性

### 3.3 唯一性约束的实现
- CloudKit 私有数据库不提供服务端唯一性约束
- 客户端校验 + CloudKit 服务端时间戳标记，"尽力而为"
- 单用户低频操作场景可接受

**跨设备竞态风险**（已知，可接受）：
- 两台设备同时创建同名客户（如都输入"华三"）：设备 A 查询→无冲突→创建；设备 B 查询→尚未同步→也无冲突→创建。结果两条同名记录写入 CloudKit，最后写入者覆盖前者，被覆盖的记录丢失
- 此风险源于无服务端唯一约束 + CloudKit 同步延迟。实际场景中单用户通常不会同时在两台设备上创建相同客户，概率极低
- 若未来需要严格唯一性，需引入服务端唯一索引或分布式锁机制（超出当前 CloudKit 能力范围）

### 3.4 总金额来源
- 精确报价单 `total_amount` 直接取自 Excel 解析值
- 不与 `quotation_items.total_price` 求和重新核算
- 明细仅用于展示，不参与金额校验

### 3.5 附件存储
- 存储方案待定（CloudKit Asset vs iCloud Drive 路径）
- 当前 `attachment_path` 字段预留
- 不影响其他字段和行为逻辑

---

## 四、CloudKit Record 映射约定

Agent 实现数据层时，每个表对应一个 CloudKit Record Type：

| 表名 | CloudKit Record Type | 备注 |
|------|---------------------|------|
| `accounts` | `Account` | |
| `channels` | `Channel` | |
| `projects` | `Project` | |
| `project_channels` | `ProjectChannel` | |
| `versions` | `Version` | |
| `quotation_items` | `QuotationItem` | |

**映射规则**：
- Swift model struct 命名与 Record Type 一致（`Account`, `Channel`, `Project`, `ProjectChannel`, `Version`, `QuotationItem`）
- 每个 model 提供 `init(record: CKRecord)` 和 `func toRecord() -> CKRecord` 方法
- UUID 字段映射为 CloudKit `CKRecord.ID` 的 `recordName`
- `created_at` / `updated_at`：取自 `CKRecord.creationDate` / `CKRecord.modificationDate` 系统字段。`init(record:)` 中读取，`toRecord()` 中不写入（CloudKit 自动维护）
- 可选字段在 `toRecord()` 中按需设置。**创建时**：非 nil 才写入，nil 不写入（CloudKit 存储为缺失）。**更新时**：非 nil 写入新值；显式传 nil 表示清除该字段（写入 NSNull）；省略该字段表示保留旧值（不写入任何内容）

**CKRecord 转换错误处理约定**：
- `init(record:)` 中遇到字段缺失：使用 Swift 默认值（`String` → `""`，`Int` → `0`，`Decimal` → `.zero`，可选类型 → `nil`），并记录 warning 日志
- `init(record:)` 中遇到类型不匹配（如期望 Int 实际为 String）：使用默认值并记录 error 日志。对于不可恢复的关键字段（如 `id`），抛出 `fatalError` 防止数据损坏
- `toRecord()` 中仅写入业务字段，不写入 `created_at` / `updated_at`（由 CloudKit 系统字段自动维护）
