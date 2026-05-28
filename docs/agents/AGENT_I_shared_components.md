# Agent I — 共享组件 (M11) 开发提示词

> **目标**：实现全部可复用 UI 组件，供 Agent D-H 在各业务 View 中使用。无数据层依赖，独立开发。

---

## 1. 要实现的功能

实现 QuoteLog 的**共享 UI 组件库 (M11)**。

### 具体交付物

| 文件 | 内容 |
|------|------|
| `Views/Components/SearchDropdownSelector.swift` | 搜索下拉选择器（用于客户/渠道选择等场景） |
| `Views/Components/AmountInputField.swift` | 金额输入框（Decimal 格式校验，最多两位小数） |
| `Views/Components/ConfirmDialog.swift` | 统一确认弹窗组件（标题 + 正文 + 确认/取消） |
| `Views/Components/ErrorToast.swift` | 统一错误提示组件（toast/alert） |

所有组件双 target（macOS + iOS），无数据层依赖。

---

## 2. 开发前必读文档

按照以下顺序阅读（不可跳过）：

1. **`docs/FUNC_SPEC.md`** — §十 共享组件交互规范（四个组件的交互约束和行为标准）。
2. **`docs/DESIGN.md`** — §三~§四 架构概览。
3. **`docs/DEV_GUIDE.md`** — §三~§六（编码规范、平台差异、禁止事项）。
4. **`docs/acceptance/M11_shared_components.md`** — 逐项自检清单。
5. **`docs/DEV_MAP.md`** — 确认文件路径。

> 注意：Agent I 无数据依赖，不需要阅读 DATABASE.md、RULES.md、COLLABORATION.md。可直接开始开发。
>
> **并行风险提示**：Agent I 与 Agent A 同为阶段 1 并行启动，但 Agent I 输出的组件接口（泛型签名、Binding 参数、回调约定）是 Agent D-H 的**隐式依赖**。组件接口一旦确定并被下游 Agent 引用，修改成本极高。因此：
> - 组件接口设计完成后，应立即在 `docs/COLLABORATION.md` 或本提示词中锁定签名，不可随意变更
> - 若发现接口需调整，必须在修改代码前通知所有下游 Agent 并更新本文档
> - 建议 Agent I 优先完成接口定义（组件签名 + 参数说明），提交后再实现内部逻辑

---

## 3. 实现的依据

> **SSOT 层级**：以下为实现要点摘要。完整接口定义以 `docs/FUNC_SPEC.md` §十 为准。若摘要与 FUNC_SPEC.md 冲突，以 FUNC_SPEC.md 为准。

**严格按 `docs/FUNC_SPEC.md` §十 的交互规范实现**。

### SearchDropdownSelector（§10.1）

```swift
struct SearchDropdownSelector<T: Identifiable & Equatable>: View {
    // 参数
    let placeholder: String               // 占位文本
    let items: [T]                        // 可选列表
    let searchText: Binding<String>       // 搜索文本
    let selectedItem: Binding<T?>         // 选中项
    let itemLabel: (T) -> String          // 显示标签
    let allowsCustomInput: Bool           // 是否允许手输新值（不在列表中的文本）

    // 行为
    // - 输入时实时过滤（前缀/包含，不区分大小写）
    // - 未匹配时：allowsCustomInput=true → 保留输入文本；false → 提示无匹配
    // - 选择已有项 → 立即绑定 selectedItem，不等待保存
    // - 下拉列表自动弹出/收起
}
```

### AmountInputField（§10.2）

```swift
struct AmountInputField: View {
    // 参数
    let placeholder: String
    let amount: Binding<Decimal?>
    let isRequired: Bool                  // 是否必填

    // 行为
    // - 仅接受数字和一个小数点（Decimal 格式，最多两位小数）
    // - 拒绝非数字字符输入
    // - 必填时：空值 → 外部保存按钮置灰（通过 isRequired 或回调通知）
    // - 正确显示千位分隔（展示层格式化，非编辑中）
}
```

### ConfirmDialog（§10.3）

```swift
struct ConfirmDialog: ViewModifier {
    // 参数
    let isPresented: Binding<Bool>
    let title: String                     // 操作名
    let message: String                   // 影响说明
    let confirmLabel: String              // "确认"
    let cancelLabel: String               // "取消"
    let onConfirm: () -> Void
    let onCancel: (() -> Void)?           // 可选，取消行为由调用方定义

    // 使用 .alert() 或自定义模态弹窗
    // 文案格式：标题（操作名）+ 正文（影响说明）+ 确认/取消按钮
}
```

### ErrorToast（§10.4）

```swift
struct ErrorToast: ViewModifier {
    // 参数
    let message: Binding<String?>
    let isRecoverable: Bool               // true=toast（不阻断），false=alert（阻断操作）

    // 行为
    // - 可恢复错误（唯一性冲突等）：toast 样式，自动消失
    // - 不可恢复错误（iCloud 不可用等）：alert 样式，阻断当前操作
    // - 错误文案由 ViewModel 的 errorMessage 属性提供，不硬编码在 View 中
}
```

---

## 4. 开发分支与流程

1. **创建分支**：从 `main` 创建 `feature/m11-shared-components`（无依赖，可直接开始）
2. **开发实现**：SearchDropdownSelector → AmountInputField → ConfirmDialog → ErrorToast
3. **自检验收**：按 `docs/acceptance/M11_shared_components.md` 逐项自检
4. **编译验证**：执行 `BuildProject`（双 target）
5. **UI 验证**：`RenderPreview` 验证各组件的不同状态（空/有值/错误）
6. **文档同步**：按 CLAUDE.md §0.3 同步更新 DEV_MAP.md
7. **提交合并**：可最早合并（无依赖其他 Agent）

---

## 5. 必须遵守的约束

- **技术栈**：SwiftUI，纯 UI 组件，无数据依赖，**禁止 Combine**
- **独立性**：不依赖任何 Model/DataService/ViewModel，仅使用 SwiftUI 原生类型
- **复用性**：通过泛型参数和 Binding 实现通用化，不使用硬编码的业务类型
- **交互规范**：严格按照 FUNC_SPEC §十 的交互行为实现，不可偏离
- **错误文案**：通过 ViewModel 属性传入，不在组件中硬编码文案（§10.4）
- **平台兼容**：双 target（macOS + iOS），注意下拉选择器在 macOS 使用 `.popover`，在 iOS 使用 `.sheet` 或 `.menu`
- **代码风格**：4 空格缩进，使用 `ViewModifier` 或独立 View struct
- **禁止**：引入数据层依赖；硬编码业务类型或错误文案；使用 Combine
