# Agent G — Excel 导入 (M8) 开发提示词（仅 macOS）

> **目标**：实现 Excel 解析引擎 + 拖入→解析→编辑→5 步保存的完整导入流程（macOS 专属）。

---

## 1. 要实现的功能

实现 QuoteLog 的 **Excel 导入全流程 (M8)**，包含两部分：

### Part 1：ExcelParser 解析引擎

| 文件 | 内容 |
|------|------|
| `ExcelParser/ExcelFormatTypes.swift` | 格式类型定义（A/B 类判定枚举）、列映射枚举、合并展开工具 |
| `ExcelParser/ExcelParser.swift` | 解析引擎：A1 关键词类型判定、合并单元格查找表构建（merge flattening）、正则元数据提取、产品表头列名匹配（最长匹配优先）、逐行产品解析、层级恢复、金额解析（去千位逗号） |

### Part 2：Excel 导入 UI

| 文件 | 内容 |
|------|------|
| `Views/Excel/ExcelImportView.swift` | 主导入视图：拖入区域 / 候选选择 / 编辑表单 |
| `Views/Excel/CandidateSelectionView.swift` | 候选项目列表（选择已有项目 或 新建模式） |
| `Views/Excel/ExcelEditView.swift` | 编辑界面：客户/渠道/项目名可编辑，产品明细+总金额+附件只读 |

以上所有文件和目录**仅 macOS target**。

---

## 2. 开发前必读文档

> **阅读顺序不可跳过。Excel 导入是项目中逻辑最复杂的模块，涉及解析、匹配、编辑、保存四个阶段的繁复业务规则。**

1. **`docs/COLLABORATION.md`** — §三 Excel 相关类型定义（`ExcelType`, `ExcelParseResult`, `ParsedProductItem`, `ExcelParser`, `ExcelParseError`）；§五 `ExcelImportViewModel` 接口（所有属性和方法签名）；§六 Excel 解析接口。
2. **`docs/EXCEL_PARSING.md`** — **全文精读**。这是解析引擎的权威设计文档，包含：A/B 类型判定（§一）、元数据提取正则（§二~§三）、合并单元格预处理（§4.0）、列定位策略（§4.4）、金额解析（§4.5）、产品层级恢复（§2.4/§3.4）、已知风险（§六）。
3. **`docs/FUNC_SPEC.md`** — §二 Excel 导入完整交互流程（§2.1~§2.7 全部子章节）。这是 UI 交互的权威来源：触发→解析→匹配→候选→编辑预填→5 步保存→放弃导入。
4. **`docs/RULES.md`** — E1-E31（Excel 导入全部规则号，逐条核对）。
5. **`docs/DATABASE.md`** — §一 了解 Version/QuotationItem/Project/Account/Channel 所有表结构（5 步保存涉及全部表）。
6. **`docs/DESIGN.md`** — §三~§四 架构概览。
7. **`docs/DEV_GUIDE.md`** — §三~§六，特别注意 §四 平台差异化（仅 macOS target）。
8. **`docs/acceptance/M8_excel_import.md`** — 逐项自检清单，全部 ✅ 方可提交。
9. **`docs/DEV_MAP.md`** — 确认文件路径。

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。Part 1 以 `docs/EXCEL_PARSING.md` 和 `docs/COLLABORATION.md` §六 为准；Part 2 以 `docs/FUNC_SPEC.md` §二 和 `docs/COLLABORATION.md` §五 为准。若摘要与 SSOT 冲突，以 SSOT 为准。

### Part 1 — ExcelParser

**严格按 `docs/EXCEL_PARSING.md` 的全部规格实现**：

- **类型判定（§1）**：遍历所有 Sheet 查找 A1 关键词（`深信服产品单台配置汇总清单` → A 类；`加点及服务续费报价汇总` → B 类）。不能假设第一个 Sheet 是报价单
- **合并单元格预处理（§4.0，强制前置）**：构建查找表 `{(row, col): topLeftValue}`，用 `getCellValue()` 替代直接 `ws.cell().value`。使用最长匹配优先策略解决关键词冲突
- **元数据提取（§2.2/§3.2）**：正则匹配（不依赖固定坐标），遍历行 1-8
  - 客户名特殊处理：纯数字占位符（`r'^\d+$'`）视为空
  - 金额解析：去千位分隔逗号，尝试 `Decimal` 转换
- **列定位（§4.4）**：按列名关键词匹配，不依赖固定列号。类型 B 注意新旧版本列数差异（13列 vs 14列）
- **产品解析（§2.4/§3.4）**：展开合并后逐行解析，序号变化=新主产品，序号相同=子项
- **输出（§5.1/§5.2）**：`ExcelParseResult` 包含所有字段

**按 `docs/COLLABORATION.md` §六 的接口签名实现 `ExcelParser.parse(fileURL:) -> ExcelParseResult`**

### Part 2 — Excel 导入 UI

**严格按 `docs/FUNC_SPEC.md` §二 的全部交互流程实现**：

- **拖入触发（E1, §2.1）**：接受 `.xlsx` 文件拖放，格式校验失败 → 弹窗报错
- **候选选择（§2.3-2.4）**：客户/渠道精确匹配 → 候选集 A∪B → 去重 → 展示"客户名+项目名"
- **编辑界面（§2.5）**：客户/渠道/项目名可编辑；产品明细/总金额/附件只读
  - 客户冲突红色警告：解析匹配到与候选不同的客户 → 红色小字提示
  - 用户修改客户字段 → 红色警告立即消失且不重现
- **5 步保存（§2.6，严格按序）**：
  1. 确定项目实体（项目名为空→报错终止）
  2. 客户校验与绑定（客户为空→报错终止；已绑定更换→确认弹窗）
  3. 渠道关联（渠道为空→报错终止；不存在→自动创建）
  4. 创建 QUOTATION 版本（原子批量写入产品明细+附件）
  5. 返回
- **事务策略**：内存准备 → `CKModifyRecordsOperation` 批量写入。任一步失败全部丢弃
- **放弃导入（§2.7）**：取消/返回/关闭窗口 → 丢弃所有编辑内容，不写入任何数据

**按 `docs/COLLABORATION.md` §五 中 `ExcelImportViewModel` 的接口实现 View**。

### 使用的共享组件（Agent I 提供）
- **SearchDropdownSelector**：客户搜索下拉选择器、渠道搜索下拉选择器
- **ConfirmDialog**：客户更换确认弹窗（Step 2 覆盖原绑定）
- **ErrorToast**：保存失败时的错误提示（客户为空、渠道必填、项目名为空等）
- **AmountInputField**：金额字段只读展示

---

## 4. 开发分支与流程

1. **环境准备**：将 CoreXLSX SPM 依赖添加到 Xcode 项目（File → Add Package Dependencies → `https://github.com/CoreXLSX/CoreXLSX`）。确保 macOS target 可 `import CoreXLSX`
2. **创建分支**：从 `feature/m3-viewmodels`（等待 Agent C 合并后）创建 `feature/m8-excel-import`
3. **开发实现**：ExcelFormatTypes → ExcelParser → 候选选择 → 编辑界面 → 导入主视图
4. **自检验收**：按 `docs/acceptance/M8_excel_import.md` 逐项自检（含触发、解析、匹配、编辑、5步保存、放弃导入全部环节）
5. **编译验证**：执行 `BuildProject`，确保 macOS target 编译通过，iOS target 不受影响
6. **UI 验证**：使用 `RenderPreview` 验证拖入区域、候选选择、编辑界面、确认弹窗
7. **文档同步**：按 CLAUDE.md §0.3 同步更新 `docs/EXCEL_PARSING.md` 和 DEV_MAP.md
8. **提交合并**

---

## 5. 必须遵守的约束

- **技术栈**：Swift 5.9+，`@Observable` ViewModel，async/await。**禁止 Combine**
- **平台限制**：**仅 macOS target**，使用 `#if os(macOS)` 包裹，不加入 iOS target
- **Excel 解析库**：使用 `CoreXLSX`（纯 Swift，MIT license）读取 `.xlsx`。通过 Swift Package Manager 集成
- **合并单元格**：Step 0 强制前置（merge flattening），必须使用查找表方案（不可修改 MergedCell.value）
- **列定位**：关键词匹配 + 最长匹配优先策略，不依赖固定列号
- **事务原子性**：5 步保存在内存准备，最后批量写入。不可逐步写入
- **UI 交互**：客户冲突红色警告 + 修改即消失；二次确认弹窗（"取消"仅终止保存不关闭编辑界面）
- **错误文案**：与 FUNC_SPEC §2.6 完全一致，不可自定义
- **离线行为**：应用启动时强制网络检查（FUNC_SPEC §九），无网络则全屏阻断。本模块无需单独处理离线逻辑
- **禁止**：View 中直接调用 CloudKit；编写不符合 EXCEL_PARSING.md 的解析逻辑；修改 COLLABORATION.md 定义的接口
