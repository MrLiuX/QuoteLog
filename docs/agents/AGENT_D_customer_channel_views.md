# Agent D — 客户与渠道视图 (M4+M5) 开发提示词

> **目标**：实现客户管理和渠道管理的全部 SwiftUI View，提供列表、创建、编辑、删除 UI。

---

## 1. 要实现的功能

实现 QuoteLog 的**客户管理 (M4) 和渠道管理 (M5) 视图层**。

### 具体交付物

**客户管理 (M4)**：
| 文件 | 内容 |
|------|------|
| `Views/Customers/CustomerListView.swift` | 客户列表（含搜索过滤），导航到创建/编辑 |
| `Views/Customers/CustomerEditView.swift` | 新建/编辑客户表单（全称/简称必填，空时保存按钮置灰） |
| `Views/Customers/CustomerRowView.swift` | 客户行视图（展示全称/简称） |

**渠道管理 (M5)**：
| 文件 | 内容 |
|------|------|
| `Views/Channels/ChannelListView.swift` | 渠道列表（含搜索过滤） |
| `Views/Channels/ChannelEditView.swift` | 新建/编辑渠道表单（名称必填） |
| `Views/Channels/ChannelRowView.swift` | 渠道行视图 |

所有 View 文件双 target（macOS + iOS）。

---

## 2. 开发前必读文档

按照以下顺序阅读（不可跳过）：

1. **`docs/COLLABORATION.md`** — §五 提供你依赖的 `CustomerListViewModel` 和 `ChannelListViewModel` 接口。§八 错误处理约定。
2. **`docs/FUNC_SPEC.md`** — §三 常规项目管理交互（了解客户在项目中的行为）；§四 渠道管理交互（创建/编辑/删除的 UI 约束）。
3. **`docs/RULES.md`** — C1-C6 客户管理规则，CH1-CH5 渠道管理规则。
4. **`docs/DESIGN.md`** — §三~§四 架构概览。
5. **`docs/DEV_GUIDE.md`** — §三~§六（编码规范、平台差异、禁止事项）。
6. **`docs/acceptance/M4_customers.md`** + **`docs/acceptance/M5_channels.md`** — 逐项自检清单。
7. **`docs/DEV_MAP.md`** — 确认文件路径对齐。

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。完整接口定义以 `docs/COLLABORATION.md` §五 为准。若摘要与 COLLABORATION.md 冲突，以 COLLABORATION.md 为准。

**严格按 `docs/COLLABORATION.md` §五 中 `CustomerListViewModel` 和 `ChannelListViewModel` 的接口实现 View**。

### 关键交互约束

**CustomerListView**：
- 列表展示 `viewModel.filteredAccounts`（全称/简称）
- 搜索框绑定 `viewModel.searchText`，实时过滤
- 点击行 → 编辑；新建按钮 → 创建表单
- 下拉刷新 或 `.task` 中调用 `viewModel.loadAccounts()`

**CustomerEditView**：
- 全称/简称 TextField，空值时"保存"按钮置灰（`.disabled`）
- 保存调用 `viewModel.createAccount` 或 `viewModel.updateAccount`
- 重名时通过 `viewModel.errorMessage` 弹出 alert（"客户已存在"）
- 删除按钮 → 二次确认弹窗 → 调用 `viewModel.deleteAccount`
- 有引用时弹出 alert（"该客户已关联项目，无法删除"）

**ChannelListView / ChannelEditView**：
- 同上模式，文案对应渠道（"渠道已存在"、"该渠道已关联项目，无法删除"）

### 通用要求
- View **仅负责 UI 渲染和用户交互**，不包含业务逻辑
- 通过 `@State private var viewModel = CustomerListViewModel()` 持有 ViewModel
- 使用 `.alert()` / `.sheet()` / `.confirmationDialog()` 处理弹窗
- 错误提示通过观察 `viewModel.errorMessage` 变化来弹出

### 使用的共享组件（Agent I 提供）
- **SearchDropdownSelector**：客户搜索下拉选择器、渠道搜索下拉选择器
- **ConfirmDialog**：删除客户/渠道时的二次确认弹窗
- **ErrorToast**：操作失败时的错误提示（客户已存在、渠道已存在、有关联项目无法删除等）

---

## 4. 开发分支与流程

1. **创建分支**：从 `feature/m3-viewmodels`（等待 Agent C 合并后）创建 `feature/m4-m5-customers-channels`
2. **开发实现**：CustomerListView/EditView/RowView → ChannelListView/EditView/RowView
3. **自检验收**：按 `docs/acceptance/M4_customers.md` 和 `docs/acceptance/M5_channels.md` 逐项自检
4. **编译验证**：执行 `BuildProject`，确保 macOS 和 iOS target 均编译通过
5. **UI 验证**：使用 `RenderPreview` 验证关键界面（列表、表单）
6. **文档同步**：按 `CLAUDE.md §0.3` 同步更新 DEV_MAP.md
7. **提交合并**

---

## 5. 必须遵守的约束

- **技术栈**：SwiftUI，`@Observable` ViewModel，async/await
- **View 职责**：仅 UI 渲染 + 用户交互触发 ViewModel 方法，不包含业务逻辑判断
- **错误提示**：通过 ViewModel.errorMessage 暴露，使用 `.alert()` 展示，不在 View 中硬编码文案
- **表单校验**：必填字段为空时保存按钮置灰（`.disabled`）
- **删除确认**：使用二次确认弹窗（`confirmationDialog` 或 `alert`）
- **代码风格**：4 空格缩进，SwiftUI 修饰符链式调用
- **平台兼容**：双 target，注意 macOS 导航使用 `NavigationSplitView`，iOS 使用 `NavigationStack`
- **离线行为**：应用启动时强制网络检查（FUNC_SPEC §九），无网络则全屏阻断。各 View 无需单独处理离线逻辑
- **禁止**：View 中直接调用 CloudKit；View 中编写业务逻辑；修改 ViewModel 接口
