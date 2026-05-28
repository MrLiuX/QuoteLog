# Agent F — 报价与版本视图 (M7) 开发提示词

> **目标**：实现报价与版本管理的全部 SwiftUI View，包括版本列表、模糊报价追加、精确报价单详情查看。

---

## 1. 要实现的功能

实现 QuoteLog 的**报价与版本管理视图层 (M7)**。

### 具体交付物

| 文件 | 内容 | 平台 |
|------|------|------|
| `Views/Quotes/VersionListView.swift` | 版本列表（ESTIMATE/QUOTATION 混合，类型视觉区分，时间排序） | 双端 |
| `Views/Quotes/EstimateAddView.swift` | 追加模糊报价表单（总金额必填，备注可选） | 双端 |
| `Views/Quotes/QuotationDetailView.swift` | 精确报价单详情（产品明细含层级展示、附件下载状态、单号/日期） | 双端 |

所有文件双 target（macOS + iOS）。

---

## 2. 开发前必读文档

按照以下顺序阅读（不可跳过）：

1. **`docs/COLLABORATION.md`** — §五 提供 `QuoteViewModel` 接口（所有属性和方法签名）。
2. **`docs/FUNC_SPEC.md`** — §五 版本管理交互（版本创建、排序、类型区分、版本修正、总金额来源）；§八 附件上传与跨端查看。
3. **`docs/RULES.md`** — V1-V6 版本管理规则，A1-A3 附件同步规则。
4. **`docs/DATABASE.md`** — §一 Version/QuotationItem 表结构。
5. **`docs/DESIGN.md`** — §三~§四。
6. **`docs/DEV_GUIDE.md`** — §三~§六，特别注意 §四 平台差异化（iOS 端的附件状态检查）。
7. **`docs/acceptance/M7_quotes.md`** — 逐项自检清单。
8. **`docs/DEV_MAP.md`** — 确认文件路径。

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。完整接口定义以 `docs/COLLABORATION.md` §五 为准。若摘要与 COLLABORATION.md 冲突，以 COLLABORATION.md 为准。

**严格按 `docs/COLLABORATION.md` §五 中 `QuoteViewModel` 的接口实现 View**。

### 关键交互约束

**VersionListView**：
- 展示 `viewModel.sortedVersions`（主排序 `createdAt ASC`，次排序 `id ASC`）
- **类型视觉区分**：
  - `ESTIMATE`：标签"模糊报价"（次要文字样式 `.secondary`）
  - `QUOTATION`：标签"精确报价单"（主要文字样式 + 附件图标 `paperclip`）
  - 两种类型**混合展示**，不分组
- 每行展示：类型标签 + 总金额 + 时间 + 备注摘要
- 点击精确报价单行 → 导航到 `QuotationDetailView`
- "追加模糊报价"按钮 → sheet 弹出 `EstimateAddView`

**EstimateAddView**：
- 总金额输入框（使用 `AmountInputField` 共享组件，Decimal 格式校验）
- 备注 TextEditor（可选）
- 保存按钮：总金额为空或 ≤0 时置灰
- 保存调用 `viewModel.addEstimate(totalAmount:notes:)` → 成功返回列表
- 错误通过 `viewModel.errorMessage` 弹出 alert
- 注意：ESTIMATE 不可有产品明细（仅 QUOTATION 可有关联明细，V6 约束）

**QuotationDetailView**：
- 展示报价单号（若有）、报价日期（若有）
- 产品明细列表：macOS 端支持展开/折叠主产品组（主产品行 + 其子项），iOS 端扁平展示但保留视觉层级（缩进、次要文字样式）
- `parentItemId != nil` 的子项：缩进展示，使用次要文字样式
- 附件区域：显示文件名，有空时显示下载按钮
  - macOS：正常下载
  - iOS：检查同步状态，若未同步完成 → 提示"文件正在上传"，不阻塞其他信息查看（A2）
- 总金额只读展示（不重算明细）

### 版本不可编辑约束（V1）
- 所有版本记录**只读展示**，不提供编辑/删除按钮
- 版本修正通过追加新版本 + 备注说明实现（在 VersionListView 中引导）

---

## 4. 开发分支与流程

1. **创建分支**：从 `feature/m3-viewmodels`（等待 Agent C 合并后）创建 `feature/m7-quotes`
2. **开发实现**：VersionListView → EstimateAddView → QuotationDetailView
3. **自检验收**：按 `docs/acceptance/M7_quotes.md` 逐项自检
4. **编译验证**：执行 `BuildProject`（双 target）
5. **UI 验证**：`RenderPreview` 验证版本列表排序、类型视觉区分、产品明细层级
6. **文档同步**：按 CLAUDE.md §0.3 同步更新 DEV_MAP.md
7. **提交合并**

---

## 5. 必须遵守的约束

- **技术栈**：SwiftUI，`@Observable` ViewModel，async/await，**禁止 Combine**
- **版本只读**：不提供编辑/删除按钮（V1），不允许修改任何版本字段
- **类型区分**：ESTIMATE 和 QUOTATION 视觉上明确区分（标签 + 样式）
- **产品明细层级**：主产品/子项通过 `parentItemId` 判断，子项缩进展示（macOS 展开折叠，iOS 扁平缩进，E25）
- **金额展示**：Decimal 格式，保留两位小数，使用共享组件 `AmountInputField`
- **附件状态**：A1-A2 已延后至 v2.0，当前版本不实现附件上传/同步功能。`attachmentPath` 字段预留但仅存储路径字符串
- **平台兼容**：双 target，注意 iOS 端无 Excel 创建功能（仅查看/下载精确报价单）
- **离线行为**：应用启动时强制网络检查（FUNC_SPEC §九），无网络则全屏阻断。各 View 无需单独处理离线逻辑
- **禁止**：View 中直接调用 CloudKit；提供版本编辑/删除功能；修改 ViewModel 接口签名
