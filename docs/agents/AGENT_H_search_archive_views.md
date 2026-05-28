# Agent H — 搜索与归档视图 (M9+M10) 开发提示词

> **目标**：实现全局搜索和归档项目浏览的全部 SwiftUI View。

---

## 1. 要实现的功能

实现 QuoteLog 的**搜索 (M9) 和归档 (M10) 视图层**。

### 具体交付物

**搜索 (M9)**：
| 文件 | 内容 |
|------|------|
| `Views/Search/SearchView.swift` | 全局搜索入口（搜索框 + 触发搜索） |
| `Views/Search/SearchResultView.swift` | 分组搜索结果展示（客户→项目→渠道，每组折叠/展开，最多 20 条） |

**归档 (M10)**：
| 文件 | 内容 |
|------|------|
| `Views/Archive/ArchiveListView.swift` | 归档项目列表（独立搜索，仅按项目名） |
| `Views/Archive/ArchiveDetailView.swift` | 归档项目详情（只读展示，快照字段客户名/渠道名） |

所有 View 文件双 target（macOS + iOS）。

---

## 2. 开发前必读文档

按照以下顺序阅读（不可跳过）：

1. **`docs/COLLABORATION.md`** — §五 提供 `SearchViewModel` 和 `ArchiveViewModel` 接口（所有属性和方法签名）。
2. **`docs/FUNC_SPEC.md`** — §六 搜索与查看交互（§6.1 全局搜索范围/字段、§6.2 三级排序分组、§6.3 归档搜索）；§七 归档行为规范（§7.3 归档后行为、§7.4 数据隔离）。
3. **`docs/RULES.md`** — S1-S8 搜索规则（模糊搜索/精确匹配/搜索范围/可搜索字段/分组/排序/分页/归档搜索），P8-P9 归档规则。
4. **`docs/DATABASE.md`** — §一 了解表结构（搜索涉及多表关联）。
5. **`docs/DESIGN.md`** — §三~§四。
6. **`docs/DEV_GUIDE.md`** — §三~§六（编码规范、禁止事项）。
7. **`docs/acceptance/M9_search.md`** + **`docs/acceptance/M10_archive.md`** — 逐项自检清单。
8. **`docs/DEV_MAP.md`** — 确认文件路径。

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。完整接口定义以 `docs/COLLABORATION.md` §五 为准。若摘要与 COLLABORATION.md 冲突，以 COLLABORATION.md 为准。

**严格按 `docs/COLLABORATION.md` §五 中 `SearchViewModel` 和 `ArchiveViewModel` 的接口实现 View**。

### SearchView / SearchResultView 关键交互约束

- 搜索框绑定 `viewModel.query`，回车或点击搜索 → `viewModel.performSearch()`
- 搜索结果**分组展示**（顺序：客户 → 项目 → 渠道，S5）
- 每组标题（如"客户 (N)"），可折叠/展开（toggle `viewModel.expandedCustomerGroup` 等）
- 每组默认展示 20 条，超过则"查看更多"按钮（S7）
- **跨组去重**：同一实体仅在最高优先级分组展示（客户 > 项目 > 渠道），不跨组重复（FUNC_SPEC §6.2）
- 搜索结果中**模糊状态项目**（`customerId==nil`）的客户名显示 `customerText` 值，使用**次要文字样式**与正式客户视觉区分（FUNC_SPEC §6.1）
- 每行展示匹配精度标识（可选：精确匹配高亮、前缀匹配加粗等视觉提示）

### ArchiveListView 关键交互约束

- 展示 `viewModel.archivedProjects`
- 独立搜索框绑定 `viewModel.searchQuery`，仅按项目名搜索（S8）
- 搜索与全局搜索完全隔离，不可串数据
- 归档项目行展示：项目名 + 客户名（来自快照字段）+ 归档标签

### ArchiveDetailView 关键交互约束

- **完全只读**：项目名、客户名、渠道名、版本列表均只读展示，不提供任何编辑入口
- 客户名展示逻辑：
  - `archivedCustomerName != nil` → 展示快照客户名（可能附带原始客户已被删除的标记）
  - `archivedCustomerName == nil` 且 `customerText != nil` → 展示"模糊客户：{customerText}"（模糊归档项目）
- 渠道名展示：来自 `projectChannel.archivedChannelName` 快照
- 版本列表只读（不可新增/编辑/删除）
- 精确报价单产品明细可查看（与活跃项目相同的 QuotationDetailView）
- 附件可下载

### 通用要求
- View 仅负责 UI 渲染和用户交互，不包含业务逻辑
- 通过 ViewModel 暴露的属性绑定 UI 状态
- 错误通过 `viewModel.errorMessage` 弹出 alert

### 使用的共享组件（Agent I 提供）
- **ErrorToast**：搜索失败或归档加载失败时的错误提示

---

## 4. 开发分支与流程

1. **创建分支**：从 `feature/m3-viewmodels`（等待 Agent C 合并后）创建 `feature/m9-m10-search-archive`
2. **开发实现**：SearchView → SearchResultView → ArchiveListView → ArchiveDetailView
3. **自检验收**：按 `docs/acceptance/M9_search.md` 和 `docs/acceptance/M10_archive.md` 逐项自检
4. **编译验证**：执行 `BuildProject`（双 target）
5. **UI 验证**：`RenderPreview` 验证搜索结果分组展示、归档列表、归档详情
6. **文档同步**：按 CLAUDE.md §0.3 同步更新 DEV_MAP.md
7. **提交合并**

---

## 5. 必须遵守的约束

- **技术栈**：SwiftUI，`@Observable` ViewModel，async/await，**禁止 Combine**
- **搜索范围**：仅未归档项目 + 正式客户名/项目名/渠道名。不搜索 `customerText`，不搜索归档项目（S3-S4）
- **分组顺序**：客户 > 项目 > 渠道，不可变更（S5）
- **排序**：精度 > 活跃度 > updated_at 倒序（S6）
- **分页**：每组最多 20 条，折叠查看更多（S7）
- **跨组去重**：同一实体仅在高优先级组展示（FUNC_SPEC §6.2）
- **模糊项目展示**：客户名用 `customerText` + 次要文字样式
- **归档隔离**：归档搜索与全局搜索完全独立（S8）
- **归档只读**：详情页不提供任何编辑入口（P9）
- **平台兼容**：双 target，注意平台 UI 适配
- **离线行为**：应用启动时强制网络检查（FUNC_SPEC §九），无网络则全屏阻断。各 View 无需单独处理离线逻辑
- **禁止**：View 中直接调用 CloudKit；View 中编写搜索/排序逻辑；修改 ViewModel 接口签名
