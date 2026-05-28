# QuoteLog Agent 行为规范

> 任何 Agent 在本仓库执行任务时，必须用中文对话和回答，必须遵守以下规则。

---

## 0. 强制工作流（不可跳过，不可省略）

以下流程是**强制执行**的。Agent 必须依次完成四个环节：动工前按 §0.1 阅读 → 编码中遵守 §0.4 文档修改约束 → 完工时按 §0.2 校验 → 完工后按 §0.3 同步文档。**仅当四项均满足时方可停止**（琐碎变更的例外见 §0.3 末尾）。

### 0.1 动工前：按任务类型阅读文档（按给定顺序，不可跳过）

Agent 首先根据任务内容判定任务类型，然后严格按照下表顺序阅读文档，每项读完方可进入下一项。

**快速判定指南**（在不阅读完整文档的情况下，按以下关键词映射即可确定任务类型。存疑时默认选择覆盖更全的路径）：

| 用户请求关键词 | 对应任务类型 |
|--------------|------------|
| "新增/修改/删除 Model/DataService/表/字段/CKRecord" | 数据层改动 |
| "调整样式/颜色/间距/字体/布局" (不改 ViewModel/DataService) | UI/交互改动 |
| "新功能/新模块/新页面" (跨越数据层+UI) | 全栈新功能 |
| "Excel/导入/解析/拖入/spreadsheet" | Excel 导入 |
| "搜索/检索" | 搜索功能 |
| "归档/存档" | 归档功能 |
| "修 bug/修复/报错/崩溃" | Bug 修复 |
| "客户/Customer/Account" | 客户管理 |
| "渠道/Channel" | 渠道管理 |
| "项目/Project" (不含 Excel/归档) | 项目管理 |
| "版本/报价/Version/Quote/Quotation" | 版本/报价 |
| "共享组件/下拉选择器/金额输入框/弹窗/Toast" | 共享组件 |
| "同时涉及多个模块" 或 "修改 8 个 ViewModel" | ViewModel 全层开发 |
| "测试/单元测试/UI 测试" | 测试代码 |
| "entitlement/CloudKit container/build settings" | 项目配置/基础设施 |
| "仅修改 .md 文件" | 文档修订 |
| 以上均不匹配 | 通用代码改动 |

> 无论选择哪种任务类型，**所有路径的第一步都是 `docs/DESIGN.md`**。此文档约 96 行，阅读耗时约 30 秒，可帮助确认任务类型判定是否正确。

| 任务类型 | 判定标准 | 必须阅读（按此顺序） |
|----------|----------|---------------------|
| **数据层改动** | 新增/修改 Model、DataService 方法、CK schema 映射 | ① `docs/DESIGN.md` → ② `docs/DATABASE.md` → ③ `docs/RULES.md`（按规则编号定位相关条目）→ ④ `docs/DEV_GUIDE.md` → ⑤ `docs/acceptance/M1_models.md` → ⑥ `docs/acceptance/M2_dataservice.md` → ⑦ `docs/DEV_MAP.md` |
| **UI/交互改动** | 新增/修改 View 或 ViewModel，不涉及数据层接口变更 | ① `docs/DESIGN.md` → ② `docs/FUNC_SPEC.md`（通读对应章节）→ ③ `docs/RULES.md`（核对相关规则编号）→ ④ `docs/DEV_GUIDE.md` → ⑤ `docs/DEV_MAP.md` |
| **全栈新功能** | 新模块、新功能，跨越数据层和 UI 层 | ① `docs/DESIGN.md` → ② `docs/DATABASE.md` → ③ `docs/FUNC_SPEC.md`（通读全相关章节）→ ④ `docs/RULES.md`（核对全相关规则编号）→ ⑤ `docs/DEV_GUIDE.md` → ⑥ `docs/acceptance/`（对应模块验收项文件）→ ⑦ `docs/DEV_MAP.md` |
| **Excel 导入** | 涉及 ExcelParser、拖入解析、5 步保存流程 | ① `docs/DESIGN.md` → ② `docs/DATABASE.md` → ③ `docs/EXCEL_PARSING.md`（格式分类、解析策略、合并单元格处理）→ ④ `docs/FUNC_SPEC.md`（§2 全文）→ ⑤ `docs/RULES.md`（E1–E31）→ ⑥ `docs/DEV_GUIDE.md` → ⑦ `docs/acceptance/M8_excel_import.md` → ⑧ `docs/DEV_MAP.md` |
| **搜索功能** | 涉及全局搜索、搜索排序、归档搜索 | ① `docs/DESIGN.md` → ② `docs/DATABASE.md`（了解表结构与被搜索字段）→ ③ `docs/FUNC_SPEC.md`（§6 全文）→ ④ `docs/RULES.md`（S1–S8）→ ⑤ `docs/DEV_GUIDE.md` → ⑥ `docs/acceptance/M9_search.md` → ⑦ `docs/DEV_MAP.md` |
| **归档功能** | 涉及项目归档、归档浏览、归档搜索 | ① `docs/DESIGN.md` → ② `docs/DATABASE.md`（了解快照字段与级联规则）→ ③ `docs/FUNC_SPEC.md`（§7 全文）→ ④ `docs/RULES.md`（P8–P9）→ ⑤ `docs/DEV_GUIDE.md` → ⑥ `docs/acceptance/M10_archive.md` → ⑦ `docs/DEV_MAP.md` |
| **Bug 修复** | 修复已知缺陷，不新增功能、不改 API/契约 | ① `docs/DESIGN.md`（相关架构段）→ ② `docs/RULES.md`（相关规则号）→ ③ `docs/DEV_MAP.md`（定位受影响文件）。**补充**：若涉及 ExcelParser/ExcelImportViewModel → 追加 `docs/EXCEL_PARSING.md`；若涉及 Model/DataService → 按数据层改动路径执行（见下方复核条款） |
| **客户管理** | 新增/修改客户相关 View/ViewModel/DataService | ① `docs/DESIGN.md` → ② `docs/RULES.md`（C1–C6）→ ③ `docs/DEV_GUIDE.md` → ④ `docs/acceptance/M4_customers.md` → ⑤ `docs/DEV_MAP.md` |
| **渠道管理** | 新增/修改渠道相关 View/ViewModel/DataService | ① `docs/DESIGN.md` → ② `docs/FUNC_SPEC.md`（§4）→ ③ `docs/RULES.md`（CH1–CH5）→ ④ `docs/DEV_GUIDE.md` → ⑤ `docs/acceptance/M5_channels.md` → ⑥ `docs/DEV_MAP.md` |
| **项目管理** | 新增/修改项目相关 View/ViewModel/DataService（不含 Excel 导入和归档） | ① `docs/DESIGN.md` → ② `docs/DATABASE.md` → ③ `docs/FUNC_SPEC.md`（§1/§3/§7）→ ④ `docs/RULES.md`（P1–P9）→ ⑤ `docs/DEV_GUIDE.md` → ⑥ `docs/acceptance/M6_projects.md` → ⑦ `docs/DEV_MAP.md` |
| **版本/报价** | 新增/修改版本/报价相关 View/ViewModel/DataService | ① `docs/DESIGN.md` → ② `docs/DATABASE.md` → ③ `docs/FUNC_SPEC.md`（§5/§8）→ ④ `docs/RULES.md`（V1–V6）→ ⑤ `docs/DEV_GUIDE.md` → ⑥ `docs/acceptance/M7_quotes.md` → ⑦ `docs/DEV_MAP.md` |
| **共享组件** | 新增/修改共享 UI 组件（下拉选择器、金额输入框、弹窗等） | ① `docs/DESIGN.md` → ② `docs/DEV_GUIDE.md` → ③ `docs/FUNC_SPEC.md`（§10 共享组件交互规范）→ ④ `docs/acceptance/M11_shared_components.md` → ⑤ `docs/DEV_MAP.md` |
| **跨模块改动** | 改动同时涉及两个及以上模块类型（如数据层+UI、客户+项目、搜索+归档） | 叠加所有涉及模块的阅读路径，去重后按顺序执行 |
| **ViewModel 全层开发** | 同时实现/修改横跨多个业务领域的 ViewModel（如 Agent C 的 8 个 ViewModel 涵盖客户、渠道、项目、版本、Excel、搜索、归档） | ① `docs/DESIGN.md` → ② `docs/DATABASE.md` → ③ `docs/FUNC_SPEC.md`（全文通读）→ ④ `docs/RULES.md`（全文通读，C1-A3 全部规则号）→ ⑤ `docs/DEV_GUIDE.md` → ⑥ `docs/COLLABORATION.md`（§四 DataService 方法签名、§五 ViewModel 接口、§六 Excel 解析接口）→ ⑦ `docs/acceptance/M3_viewmodels.md` → ⑧ `docs/acceptance/`（M4-M11 全部对应模块验收文件）→ ⑨ `docs/DEV_MAP.md` |
| **通用代码改动** | 无法归入上述任何类型的代码改动（如全局日志系统、错误处理重构、性能优化、代码清理等） | ① `docs/DESIGN.md` → ② `docs/DEV_GUIDE.md` → ③ `docs/DEV_MAP.md` → ④ 自行判定受影响模块，参考最佳实践规划健壮的思考与执行路径后方可动工（见下方"重要补充"） |
| **测试代码** | 新增/修改单元测试或 UI 测试文件 | ① `docs/DESIGN.md` → ② `docs/DEV_GUIDE.md` → ③ 被测模块对应的 `docs/acceptance/` 验收文件（如测试 Excel 导入则读 M8，测试客户管理则读 M4）→ ④ `docs/DEV_MAP.md` |
| **项目配置/基础设施** | 修改 entitlement、CloudKit 容器配置、build settings、scheme 等项目配置 | ① `docs/DESIGN.md` → ② `docs/SETUP.md`（环境搭建指南）→ ③ `docs/DEV_GUIDE.md` → ④ `docs/DEV_MAP.md` |
| **文档修订** | 仅修改文档文件（`docs/*.md`、`CLAUDE.md`），不涉及代码变更 | ① `docs/DESIGN.md` → ② 相关文档（按修改目标定位）→ ③ `docs/DEV_MAP.md`（更新变更日志） |

**重要补充**：

- **任务类型判定优先级**：当任务同时匹配"UI/交互改动"和某个具体模块类型（如客户管理、渠道管理等）时，**具体模块类型优先生效**。判定标准："UI/交互改动"仅适用于不涉及特定业务模块的纯通用 UI 调整（如修改全局主题色、调整列表行间距、统一按钮圆角等）。凡涉及具体业务模块的 View/ViewModel 修改（如修改 CustomerListView），一律按对应模块类型处理。若无法确定是否"涉及具体模块"，默认选择覆盖更全的模块类型路径（含 ACCEPTANCE 校验）。
- **纯 UI 调整豁免**：当变更仅限于文案调整、布局微调、样式修改（padding/color/font size/间距等纯样式参数）等不影响业务逻辑和数据流的纯 UI 调整时，不适用具体模块类型优先规则，按"UI/交互改动"路径执行。判定标准：不改动 ViewModel、DataService 或 Model 层。
- **跨模块叠加通用公式**：当任务同时涉及多个模块类型时，**叠加所有涉及类型的阅读路径，去重后按顺序执行**。此规则适用于所有跨模块组合（如"修改客户列表 UI + 调整客户查询方法"、"Excel 导入 + 版本管理"等），不限于特定组合。当任务同时匹配"Excel 导入"和"版本/报价"时（如修改 `addQuotation` 方法涉及 Excel 解析），示例叠加：Excel 导入路径（含 EXCEL_PARSING.md + §2 + E1–E31 + M8）+ 版本/报价路径中的 V1–V6 + §5/§8 + M7（因 Excel 导入路径侧重于解析流程，版本管理通用规则和 M7 验收项需从版本/报价路径补充）。
- **任务类型判定复核**：Agent 必须在开始执行前明确陈述其任务类型判定及理由。若实际变更涉及数据层（Model/DataService/CK 映射），即使声称"Bug 修复"，也须按数据层改动路径执行。判定存疑时，默认选择覆盖更全的路径（含 `docs/DATABASE.md` + `docs/acceptance/` 对应文件）。
- **文档间矛盾处理**：若发现两个或多个文档对同一行为的描述互相矛盾，**禁止静默选择其一**。Agent 必须暂停执行，向用户报告矛盾的具体内容（引用各文档的原文），待用户确认正确的行为后再修订文档、最后动代码。
- **通用代码改动路径**：当任务无法归入任何具体模块类型时，Agent 必须首先阅读 DESIGN → DEV_GUIDE → DEV_MAP 了解全局，然后自行判定受影响模块和潜在风险，参考项目最佳实践（简洁优先、精准修改、目标驱动）规划一个健壮的思考与执行路径，向用户陈述后方可动工。
- **阅读验证机制**：Agent 在完成 §0.1 全部阅读后，必须输出一份简要的"阅读确认"：列出 3–5 条与本任务直接相关的规则编号/文档章节，并各用一句话说明其与任务的关联。此为阅读的客观痕迹，不可跳过。
- **凡涉及 ViewModel 的任务**（新建/修改任何 `*ViewModel.swift`），§0.1 阅读路径须额外包含 `docs/acceptance/M3_viewmodels.md`（通用要求：`@Observable` 宏、通过 DataService actor 访问数据、`async/await` 异步操作、错误状态通过 `@Observable` 属性暴露）。
- 读完若文档与代码或任务要求冲突：**先修订文档或向用户确认**，再动代码。禁止静默改产品语义。
- 读完方可开始编码。**不允许**边写边查文档。

---

### 0.2 完工前：按任务类型逐项校验（全部通过方可停止）

代码编写完成后，Agent 必须严格按照下表逐项校验。**每一项必须通过，任一项未通过则继续修改直到通过。全部通过后方可声称"完成"。**

| 任务类型 | 必须逐项校验（按此顺序，每项确认通过） |
|----------|--------------------------------------|
| **数据层改动** | ① `docs/DATABASE.md` — 字段类型、约束、CK 映射是否与实现一致 ② `docs/RULES.md` 对应规则号 — 逐条核对 DataService 行为是否符合业务规则 ③ `docs/acceptance/M1_models.md` + `docs/acceptance/M2_dataservice.md` — 逐项自检，每项 ✅ ④ `docs/DEV_GUIDE.md` §6 禁止事项 — 逐一核对 ⑤ `BuildProject` — 编译通过 |
| **UI/交互改动** | ① `docs/FUNC_SPEC.md` 对应章节 — 逐条核对交互行为是否与实现一致 ② `docs/RULES.md` 对应规则号 ③ `docs/DEV_GUIDE.md` §6 — 逐一核对 ④ `BuildProject` |
| **全栈新功能** | ① 叠加所有涉及模块的校验项 ② `docs/acceptance/integration.md` 跨模块集成检查逐项核对 ③ `docs/DEV_GUIDE.md` §6 禁止事项 — 逐一核对 ④ `BuildProject` — 编译通过 |
| **客户管理** | ① `docs/RULES.md` 规则 C1–C6 — 逐条核对交互行为是否与实现一致 ② `docs/acceptance/M4_customers.md` — 逐项自检 ③ `docs/DEV_GUIDE.md` §6 ④ `BuildProject` |
| **渠道管理** | ① `docs/FUNC_SPEC.md` §4 + `docs/RULES.md` CH1–CH5 — 逐条核对 ② `docs/acceptance/M5_channels.md` — 逐项自检 ③ `docs/DEV_GUIDE.md` §6 ④ `BuildProject` |
| **项目管理** | ① `docs/FUNC_SPEC.md` §1/§3/§7 + `docs/RULES.md` P1–P9 — 逐条核对 ② `docs/acceptance/M6_projects.md` — 逐项自检 ③ `docs/DEV_GUIDE.md` §6 ④ `BuildProject` |
| **版本/报价** | ① `docs/FUNC_SPEC.md` §5/§8 + `docs/RULES.md` V1–V6 — 逐条核对 ② `docs/acceptance/M7_quotes.md` — 逐项自检 ③ `docs/DEV_GUIDE.md` §6 ④ `BuildProject` |
| **Excel 导入** | ① `docs/EXCEL_PARSING.md` — 格式分类、解析策略、合并单元格处理是否与实现一致 ② `docs/FUNC_SPEC.md` §2 + `docs/RULES.md` E1–E31 — 逐条核对 ③ `docs/acceptance/M8_excel_import.md` — 逐项自检 ④ `docs/DEV_GUIDE.md` §6 ⑤ `BuildProject` |
| **搜索功能** | ① `docs/FUNC_SPEC.md` §6 + `docs/RULES.md` S1–S8 — 逐条核对 ② `docs/acceptance/M9_search.md` — 逐项自检 ③ `docs/DEV_GUIDE.md` §6 ④ `BuildProject` |
| **归档功能** | ① `docs/FUNC_SPEC.md` §7 + `docs/RULES.md` P8–P9 — 逐条核对 ② `docs/acceptance/M10_archive.md` — 逐项自检 ③ `docs/DEV_GUIDE.md` §6 ④ `BuildProject` |
| **共享组件** | ① `docs/acceptance/M11_shared_components.md` — 逐项自检 ② `docs/DEV_GUIDE.md` §6 — 逐一核对 ③ `BuildProject` |
| **跨模块改动** | 叠加所有涉及模块的校验项 + `docs/acceptance/integration.md` 跨模块集成检查逐项核对 + `docs/DEV_GUIDE.md` §6 + `BuildProject` |
| **通用代码改动** | ① `docs/DEV_GUIDE.md` §6 禁止事项 — 确认不引入禁止模式 ② 自行判定的受影响模块验收项 — 逐项核对 ③ `BuildProject` — 编译通过 |
| **Bug 修复** | ① `docs/RULES.md` 对应规则号 — 确认修复后行为符合规则 ② `docs/DEV_GUIDE.md` §6 — 确认不引入禁止模式 ③ `BuildProject` |
| **测试代码** | ① `docs/DEV_GUIDE.md` §6 — 逐一核对 ② `BuildProject` — 编译通过 ③ `RunAllTests` — 全部测试通过（不可仅编译不运行） |
| **项目配置/基础设施** | ① `docs/DEV_GUIDE.md` §6 — 逐一核对 ② `BuildProject` — 编译通过 |
| **文档修订** | ① 确认所有文档间交叉引用一致、无矛盾 ② `docs/DEV_MAP.md` 变更日志已追加本轮摘要 |

**重要补充**：
- 校验意味着**逐条对比文档与代码实现**，而非"凭印象觉得应该对了"。
- 每项校验通过方可进入下一项。发现偏差 → 修正代码 → 重新校验该项。
- 若某项在文档中找不到对应描述，视为文档缺失，须**先补文档再继续**。
- `BuildProject` 必须实际执行，不接受"看起来能编译"。
- 校验通过后进入 §0.3（文档同步），不可跳过。
- **校验追溯机制**：Agent 在完成 §0.2 校验后，必须输出一份简要的"校验确认"：将验收清单中的关键项（至少覆盖所有涉及模块的 acceptance 文件）逐条映射到具体代码位置（文件:行号或方法名）。此映射表是代码审查和未来回归的审计线索，不可跳过。
- **验收清单签核**：Agent 完成逐项校验后，必须将对应 acceptance 文件中的 `- [ ]` 改为 `- [x]`（仅限本 Agent 负责的模块），并在文件末尾追加校验记录行：`> ✅ 校验通过 — YYYY-MM-DD — [Agent 名称] — 通过 [N]/[M] 项`。若部分项不适用，标注 `- [~]` 并注明原因（如"延后至 v2.0"）。此签核是代码审查和未来回归的审计线索，不可跳过。
- **凡涉及 ViewModel 的任务**（新建/修改任何 `*ViewModel.swift`），额外校验 `docs/acceptance/M3_viewmodels.md` 通用要求：`@Observable` 宏、通过 DataService actor 访问数据、`async/await` 异步操作、错误状态通过 `@Observable` 属性暴露。

---

### 0.3 完工后：同步修改相关文档（强制执行，不可跳过）

代码编写完成且通过 §0.2 校验后，Agent **必须**审视本轮所有代码变更，将变更反映到对应的文档中。**代码是文档的唯一真相来源，文档必须与代码保持同步。**

**核心原则**：凡是代码中**新增、修改、删除**了以下任何一项，对应的文档**必须在同一轮任务中**同步更新，不得延期、不得遗漏。

| 代码变更 | 必须同步的文档 | 同步内容 |
|----------|---------------|----------|
| 新增/修改/删除 Model 字段 | `docs/DATABASE.md`、`docs/acceptance/M1_models.md` | 更新对应表的字段定义、类型、约束、CK 映射说明；同步新增/修改 M1 对应模型验收项 |
| 新增/修改/删除 DataService 方法签名或行为 | `docs/DATABASE.md`（如涉及查询逻辑）、`docs/DEV_MAP.md` | 更新方法索引表、功能摘要 |
| 新增/修改/删除业务规则或状态流转 | `docs/FUNC_SPEC.md`、`docs/RULES.md`、`docs/acceptance/`（对应模块验收文件） | 更新对应规则编号的详情、状态机图、边界条件；同步新增/修改对应模块验收项 |
| 新增/修改/删除 UI 交互行为 | `docs/FUNC_SPEC.md` | 更新对应章节的交互描述、字段行为、弹窗文案 |
| 新增/修改/删除 View 或 ViewModel | `docs/DEV_MAP.md`、`docs/acceptance/M3_viewmodels.md`（或对应模块验收文件） | 更新模块/文件职责表、ViewModel↔View 映射表；同步新增/修改对应验收项 |
| 新增/修改/删除架构分层、模块边界或编译条件 | `docs/DEV_GUIDE.md` | 更新架构图、模块清单、平台差异化说明 |
| 新增/修改/删除 Excel 解析逻辑（格式分类、正则匹配、合并策略、字段映射） | `docs/EXCEL_PARSING.md` | 更新对应格式类型的解析策略、元数据提取规则、产品映射表、已知风险 |
| 新增/修改/删除功能验收条件 | `docs/acceptance/`（对应模块验收文件） | 更新对应模块的验收项 |
| 新增/修改/删除文件或目录 | `docs/DEV_MAP.md` | 更新目录结构树、文件职责表 |
| 修改任何被文档引用的常量或枚举值 | 引用该值的文档 | 更新对应值，保持文档中的示例与代码一致 |
| 修改 CLAUDE.md 本身（新增/修改/删除行为规则） | `docs/DEV_MAP.md` | 更新变更日志 |

**操作要求**：

1. **审视范围**：用 `git diff` 审视本轮所有变更，逐文件逐行确认是否有需要同步文档的内容。
2. **同步时机**：在同一轮任务中完成，不得留到"下次再补"。文档同步是完工的必要条件。
3. **冲突处理**：如果文档中的描述与代码实现无法调和（如文档描述的行为是设计意图，但代码临时简化了），必须在代码中加注释说明差异，并在文档中标注"当前实现简化了 X，详见代码注释"。
4. **新增内容**：如果代码新增了文档中不存在的概念（新规则、新字段含义、新交互），必须新增文档条目，不得让文档落后于代码。
5. **DEV_MAP.md 最后更新**：在所有文档同步完成后，最后更新 `docs/DEV_MAP.md` 的变更日志（日期 + 变更摘要）。

**违反后果**：文档与代码不一致是项目可维护性的最大杀手。Agent 不得以"忘记"、"觉得不重要"、"下次统一补"为由跳过。**例外**：如果本轮变更**仅涉及视觉属性调整**（如修改 padding/color/font size/间距等纯样式参数，不改变任何交互行为、不新增/删除 UI 元素、不影响数据流），可跳过 FUNC_SPEC 更新，但仍须更新 DEV_MAP.md 变更日志。此为 §0 强制工作流的唯一例外。

---

### 0.4 编码过程中：文档修改的强制约束（不可跳过）

**核心原则**：文档是代码的规格说明书。一旦开始编码，文档中已确立的逻辑即为"事实来源"，代码为其实现。**Agent 在编码过程中无权擅自修改文档中的已有逻辑。**

| 场景 | 允许的操作 | 禁止的操作 |
|------|-----------|-----------|
| 实现文档中已定义的规则/行为 | 按文档编写代码 | — |
| 新增了文档中不存在的概念（新 Model 字段、新 DataService 方法、新交互等） | **追加**新条目到对应文档（§0.3） | — |
| 发现文档中的规则/逻辑与代码实现需求**矛盾** | **暂停编码**，向用户报告矛盾（引用各文档原文），**等待用户确认**后再动文档 | ❌ 擅自修改文档逻辑 |
| 发现文档中存在**逻辑漏洞**或**未定义行为** | **暂停编码**，向用户报告漏洞（说明场景、影响、建议），**等待用户确认**后再动文档 | ❌ 自行填补漏洞 |
| 发现文档中存在**设计缺陷**（如某规则在边缘情况下会导致不合理结果） | **暂停编码**，向用户报告缺陷（说明触发条件、影响范围、至少两种修正方案），**等待用户决策** | ❌ 自行修改设计 |
| 发现文档描述的需求**已过时**（被新需求取代，文档与代码一致但均已落后） | **暂停编码**，向用户报告并提供新需求上下文，**等待用户确认** | ❌ 擅自按新需求修改 |

**文档修改后的强制交叉审核流程**：

当用户确认了文档修改方向后，Agent 必须执行以下流程，**不可跳过**。每完成一项，将 `- [ ]` 改为 `- [x]`：

- [ ] **定位影响范围**：列出所有受影响的文档文件、章节和规则编号
- [ ] **统一修改**：同步更新所有受影响文档，确保无遗漏
- [ ] **文档间一致性核对**：修改后的描述在所有文档中互不矛盾
- [ ] **文档-代码一致性核对**：修改后的文档与已有代码实现无冲突（若代码已存在）
- [ ] **编号/引用一致性核对**：规则编号、章节引用在所有文档中正确指向
- [ ] **更新 DEV_MAP.md 变更日志**：记录本次文档修改的摘要

**重要说明**：
- §0.4 与 §0.3 的关系：§0.3 是编码完成后的**例行同步**（追加新内容），§0.4 是编码过程中发现文档缺陷时的**受控修订**（修改已有逻辑）。两者不可混淆。§0.3 的"新增内容"规则仍然适用——编码中新增的概念通过 §0.3 追加。
- 若 Agent 未经用户同意擅自修改文档已有逻辑，视为**严重违规**。用户有权回退所有变更并要求重新执行。

---

## 1. 先思考，再编码

**不假设，不隐藏困惑，暴露取舍。**

在实现之前：
- 明确陈述你的假设。如果不确定，先问。
- 如果存在多种解读，列出它们——不要默默选择。
- 如果有更简单的方案，说出来。在合理时提出反对意见。
- 如果有不清楚的地方，停下来，指出困惑点，提问。

---

## 2. 简洁优先

**用最少的代码解决问题。不写推测性代码。**

- 不实现超出需求范围的功能。
- 不为单次使用的代码创建抽象。
- 不做未被要求的"灵活性"或"可配置性"。
- 不处理不可能发生的错误场景。
- 如果写了 200 行但 50 行就能搞定，重写。

自问："一个资深工程师会说这过度复杂吗？" 如果是，简化它。

---

## 3. 精准修改

**只动必须动的。只清理自己造成的混乱。**

编辑已有代码时：
- 不"改进"相邻的代码、注释或格式。
- 不重构没坏的东西。
- 匹配已有风格，即使你的做法不同。
- 如果发现无关的死代码，口头提及——不要删除。

当你的改动产生孤儿代码时：
- 删除**你的改动**造成的无用 import、变量、函数。
- 不删除已存在的死代码，除非明确要求。

检验标准：每一行改动都应直接追溯到用户的需求。

---

## 4. 目标驱动

**定义成功标准。循环直到验证通过。**

将任务转化为可验证的目标：
- "添加校验" → "为无效输入写测试，然后让它们通过"
- "修 bug" → "写复现测试，然后让它通过"
- "重构 X" → "确保重构前后测试均通过"

对于多步骤任务，给出简要计划：
```
1. [步骤] → 验证: [检查点]
2. [步骤] → 验证: [检查点]
3. [步骤] → 验证: [检查点]
```

清晰的成功标准让你能独立推进。模糊的标准（"让它能工作"）需要不断追问。

---

## 5. QuoteLog 项目：不可偏离的产品与技术事实

本仓库为 **QuoteLog 销售助手**（macOS + iOS，SwiftUI + CloudKit）。Agent 在修改或新增代码时不得丢失下列约束。**所有细节以文档为准，本节仅为速查，不可替代 §0 的完整阅读路径。**

### 5.1 权威文档

文档索引详见 `docs/DESIGN.md §二`。规则编号在 `docs/RULES.md`。验收清单在 `docs/acceptance/` 目录。

### 5.2 技术栈与边界

| 层级 | 技术 | 约束 |
|------|------|------|
| UI | SwiftUI | macOS + iOS 双端 |
| 数据 | CloudKit 私有数据库 | 同 Apple ID 同步 |
| 并发 | Swift Actor + async/await | **禁止使用 Combine** |
| 平台 | `#if os(macOS)` / `#if os(iOS)` | 条件编译，不按文件名或 target 区分 |
| 时间戳 | CloudKit 服务端时间 | **禁止客户端 `Date()`** |
| 存储 | CloudKit Asset（待定） | 附件存储方案不影响其他功能 |

### 5.3 命名与文档同步

- **变量 / 函数 / 类型 / SwiftUI View**：命名须与 `docs/DATABASE.md`、`docs/FUNC_SPEC.md` 中的约定一致（例如表字段、规则编号引用的概念）。
- 若为合理的内部实现而文档未出现同名概念：在定义处增加简短中文注释，说明含义。
- 若该命名代表对外契约（新 Model 字段、新 DataService 方法、新 ViewModel 属性）：**同一任务内反补文档** — 更新 `docs/DATABASE.md` 或 `docs/FUNC_SPEC.md` 中最贴切者，并视情况更新 `docs/DEV_MAP.md`。
- **禁止**长期用与文档不一致的标识符表示同一业务实体。

### 5.4 核心业务约束速查

核心业务约束的权威定义见 `docs/DESIGN.md §四`（架构决策）和 `docs/RULES.md`（规则编号 C1–A3 全集）。以下为最易出错的要点：

- **时间戳**：所有时间戳取自 `CKRecord.creationDate` / `CKRecord.modificationDate` 系统字段，禁止 `Date()`
- **版本只增不删**：创建后不可编辑/删除，修正通过追加新版本
- **客户绑定**：模糊→确定单向不可逆（常规编辑）；Excel 导入可覆盖但需二次确认，绝不能退回模糊状态
- **归档快照**：归档时冗余写入客户名/渠道名到快照字段，归档后数据自包含
- **项目名唯一性**：仅与未归档项目比较，归档项目名可被新项目复用
- **并发**：禁止 Combine，统一 async/await + Swift Actor

---

## 6. 注释与 DEV_MAP.md 维护

本节与 §3（精准修改）的关系：**禁止**批量重写与本次任务无关的旧文件/旧注释；但对本轮 diff 触及的函数、组件、配置，必须按下列要求补充说明，并更新 `docs/DEV_MAP.md`。

### 6.1 注释语言与粒度

- **语言**：优先中文，关键句可附英文专有名词。
- **与 §5.3 的关系**：凡首次出现且文档未逐字记载的符号，须在定义处注释含义；契约级名称以文档为准并反补文档。
- **必须写注释**的场景：
  - 业务状态机转换条件（模糊→确定、归档逻辑）
  - CloudKit 操作的关键约束（唯一性校验、时间戳来源）
  - 平台差异分支（`#if os(macOS)` / `#if os(iOS)`）的行为差异
  - 与产品文档不一致的风险点（如 Demo 级唯一性校验）
- **函数 / 类型**：对非一眼可读的导出函数、ViewModel 方法、DataService Actor 方法，在声明上方用简短注释说明入参、返回值、副作用。
- **代码段**：对超过约 15 行且含分支的逻辑块，用 1–3 行说明意图。不写"循环遍历数组"这类废话。
- **禁止**：整文件冗长教程式注释；注释与代码矛盾（改了逻辑必须改注释）。

### 6.2 `docs/DEV_MAP.md` 维护节奏

- **何时更新**：完工前（§0.2 校验通过后）更新。同一任务中只要发生以下任一情况，在任务末尾更新：
  - 新增或删除业务相关源文件
  - 新增或变更 DataService 方法
  - 新增 ViewModel 或 View
  - 核心算法实现首次落地或行为变更（Excel 解析、搜索排序等）
- **更新内容**：同步修订 `docs/DEV_MAP.md` 中对应表格 — 文件职责、类型/方法列表、目录树概要、变更日志（一行摘要 + 日期）。
- **不必**为每个 getter/setter 单独占行；合并为「`xxx` 模块：负责 …」即可。
- 若仅一字面量或样式微调，可**不**改 `docs/DEV_MAP.md`。

### 6.3 与「简洁优先」的平衡

- 注释与 `DEV_MAP` 的目的是降低交接与多 Agent 协作成本。优先命名准确，再用注释补业务与边界。
