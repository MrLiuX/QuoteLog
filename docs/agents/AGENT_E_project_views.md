# Agent E — 项目管理视图 (M6) 开发提示词

> **目标**：实现项目管理的全部 SwiftUI View，包括项目创建、编辑、详情、归档确认 UI。

---

## 1. 要实现的功能

实现 QuoteLog 的**项目管理视图层 (M6)**。

### 具体交付物

| 文件 | 内容 |
|------|------|
| `Views/Projects/ProjectListView.swift` | 项目列表（支持按归档状态/客户过滤） |
| `Views/Projects/ProjectCreateView.swift` | 新建项目表单（名称/客户/渠道必填） |
| `Views/Projects/ProjectDetailView.swift` | 项目详情（客户绑定状态展示、渠道列表、版本列表入口） |
| `Views/Projects/ProjectEditView.swift` | 编辑项目（名称修改、客户字段根据绑定状态只读/可编辑、新增渠道关联） |

所有 View 文件双 target（macOS + iOS）。

---

## 2. 开发前必读文档

按照以下顺序阅读（不可跳过）：

1. **`docs/COLLABORATION.md`** — §五 提供你依赖的 `ProjectViewModel` 接口（所有属性和方法签名）。
2. **`docs/FUNC_SPEC.md`** — §一 项目客户状态机（模糊/确定状态定义与流转）；§三 常规项目管理交互（创建/编辑字段行为、客户绑定不可逆）；§七 归档行为规范（触发、执行、归档后行为）。
3. **`docs/RULES.md`** — P1-P9 项目管理所有规则。尤其注意：P1（项目名仅未归档全局唯一）、P2（创建时客户必填）、P4（已绑定客户只读）、P5（可新增渠道不可删除）、P8-P9（归档逻辑）。
4. **`docs/DATABASE.md`** — §一 Project/ProjectChannel 表结构。
5. **`docs/DESIGN.md`** — §三~§四。
6. **`docs/DEV_GUIDE.md`** — §三~§六（编码规范、平台差异、禁止事项）。
7. **`docs/acceptance/M6_projects.md`** — 逐项自检清单。
8. **`docs/DEV_MAP.md`** — 确认文件路径。

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。完整接口定义以 `docs/COLLABORATION.md` §五 为准。若摘要与 COLLABORATION.md 冲突，以 COLLABORATION.md 为准。

**严格按 `docs/COLLABORATION.md` §五 中 `ProjectListViewModel` 和 `ProjectViewModel` 的接口实现 View**。

### 关键交互约束

**ProjectListView**：
- 使用 `ProjectListViewModel` 管理列表数据源
- 列表展示 `viewModel.projects`，支持按归档状态/客户过滤
- `.task` 中调用 `viewModel.loadProjects(isArchived:customerId:)`

**ProjectCreateView**：
- 项目名 TextField（必填，空时保存置灰）
- 客户字段：搜索下拉选择器（选择正式客户 binding `customerId`）或手动输入模糊文本（binding `customerText`）。两者不可同时为空（P2）
- 渠道字段：搜索下拉选择器或输入新渠道名（必填，CH5）
- 保存调用 `viewModel.createProject(...)` → 成功返回列表；失败显示 errorMessage

**ProjectDetailView**：
- 展示项目名、客户显示名（正式客户名 或 "模糊客户：{customerText}"）
- 客户展示：已绑定正式客户 → 显示全称+小标签"已绑定"；模糊状态 → 显示次要文字样式（与正式客户视觉区分）
- 渠道列表：展示所有 project_channel，每个可点击查看版本
- 归档按钮 → 设置 `viewModel.showArchiveConfirmation = true` → 弹窗确认 → 调用 `viewModel.archiveProject()`
- 归档后所有编辑入口隐藏/置灰

**ProjectEditView**：
- 项目名：可编辑（唯一性校验，冲突弹窗"该项目名已被占用"）
- 客户字段：模糊状态 → 搜索下拉选择器可绑定正式客户；已绑定 → **只读**（Text 展示 + "已绑定，不可修改"提示。P4 约束）
- 渠道关联：展示已有列表（不可删除），底部新增按钮（搜索下拉 + 追加，P5 约束）
- 保存：调用对应 ViewModel 方法

### 归档确认弹窗
- 文案：`"归档后项目将变为只读，不可编辑或新增报价，且不会出现在搜索结果中。确认归档？"`
- 确认 → `viewModel.archiveProject()`
- 取消 → 关闭弹窗，状态不变

### 使用的共享组件（Agent I 提供）
- **SearchDropdownSelector**：客户搜索下拉选择器、渠道搜索下拉选择器
- **ConfirmDialog**：归档二次确认弹窗
- **ErrorToast**：操作失败时的错误提示（项目名已被占用等）

---

## 4. 开发分支与流程

1. **创建分支**：从 `feature/m3-viewmodels`（等待 Agent C 合并后）创建 `feature/m6-projects`
2. **开发实现**：ProjectCreateView → ProjectDetailView → ProjectEditView → ProjectListView
3. **自检验收**：按 `docs/acceptance/M6_projects.md` 逐项自检
4. **编译验证**：执行 `BuildProject`（双 target）
5. **UI 验证**：`RenderPreview` 验证详情页、编辑表单、归档确认弹窗
6. **文档同步**：按 CLAUDE.md §0.3 同步更新 DEV_MAP.md
7. **提交合并**

---

## 5. 必须遵守的约束

- **技术栈**：SwiftUI，`@Observable` ViewModel，async/await，**禁止 Combine**
- **View 职责**：仅 UI 渲染 + 交互触发，不包含业务逻辑（客户绑定状态机由 ViewModel 管理）
- **客户绑定 UI 约束**：已绑定正式客户 → 客户字段只读（P4）；模糊状态 → 可选正式客户或输入模糊文本
- **渠道关联约束**：可新增关联，不可删除已有（P5）
- **归档后 UI**：所有编辑入口隐藏/置灰，仅保留查看功能（P9）
- **表单校验**：空值 → 保存按钮置灰；项目名冲突 → alert "该项目名已被占用"
- **平台兼容**：双 target，macOS/iOS 导航结构适配
- **离线行为**：应用启动时强制网络检查（FUNC_SPEC §九），无网络则全屏阻断。各 View 无需单独处理离线逻辑
- **禁止**：View 中直接调用 CloudKit；编写业务逻辑；修改 ViewModel 接口签名
