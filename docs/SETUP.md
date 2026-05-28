# QuoteLog 开发环境搭建指南

> 本文档为所有开发 Agent 和新成员提供标准化的开发环境搭建步骤。在编写任何代码之前，必须逐项完成以下配置。

---

## 一、基础环境

| 项目 | 要求 | 验证方式 |
|------|------|----------|
| macOS 版本 | macOS 14.0+ |  > About This Mac |
| Xcode 版本 | 16.0+ | `xcodebuild -version` |
| Swift 版本 | 5.9+ | `swift --version` |
| Git | 2.40+ | `git --version` |
| Apple ID | 已登录 iCloud，启用 CloudKit | System Settings > Apple ID > iCloud > iCloud Drive (ON) |

---

## 二、克隆并打开项目

```bash
git clone <repo-url> QuoteLog
cd QuoteLog
open QuoteLog.xcodeproj  # 或 .xcworkspace（如使用 SPM）
```

---

## 三、Xcode 项目配置

### 3.1 Target 与 Bundle Identifier

| Target | Bundle ID 前缀 | 说明 |
|--------|---------------|------|
| macOS | `com.quotelog.mac` | 完整功能，含 Excel 导入 |
| iOS | `com.quotelog.ios` | 不含 Excel 导入 |

### 3.2 编译验证

执行 `BuildProject`：在 Xcode 中分别选择 macOS target 和 iOS target，按 ⌘B 编译。双 target 均编译通过方可开始开发。

---

## 四、SPM 依赖

### 4.1 CoreXLSX（Agent G 专属，仅 macOS target）

1. Xcode 菜单 → File → Add Package Dependencies...
2. 搜索框输入：`https://github.com/CoreXLSX/CoreXLSX`
3. Dependency Rule: 选 "Up to Next Major Version"，最低版本 `1.0.0`
4. Add to Target: **仅勾选 macOS target**（不加入 iOS target）

> 其余 Agent 不引入任何第三方依赖（仅使用 Foundation + CloudKit + SwiftUI）。

---

## 五、CloudKit 配置

### 5.1 在 Apple Developer 中启用 CloudKit

1. 登录 [developer.apple.com](https://developer.apple.com)
2. Certificates, Identifiers & Profiles → Identifiers → 选择 App ID
3. 确认 iCloud 能力已开启，勾选 CloudKit

### 5.2 在 Xcode 中配置

1. Target → Signing & Capabilities
2. 点击 "+" → 添加 "iCloud"
3. 勾选 "CloudKit"
4. 确认 container 名称与 `DataService.swift` 中的 `CKContainer(identifier:)` 一致

### 5.3 CloudKit Dashboard 创建 Record Types

登录 [CloudKit Dashboard](https://icloud.developer.apple.com/dashboard)，在对应 container 的 Schema 中创建以下 Record Types（详见 `docs/DATABASE.md` §一）：

| Record Type | 关键字段 |
|-------------|---------|
| `Account` | `full_name`(String), `short_name`(String) |
| `Channel` | `name`(String) |
| `Project` | `name`(String), `customer_id`(String), `customer_text`(String), `is_archived`(Int) |
| `ProjectChannel` | `project_id`(String), `channel_id`(String), `archived_channel_name`(String) |
| `Version` | `project_channel_id`(String), `type`(String), `total_amount`(Double) |
| `QuotationItem` | `version_id`(String), `name`(String), `unit_price`(Double), `quantity`(Int) |

> 所有 Record Type 的字段定义和约束以 `docs/DATABASE.md` 为准。CloudKit Dashboard 中字段类型须与文档一致。

---

## 六、开发分支策略

所有 Agent 从 `main` 分支创建各自的 feature 分支：

| Agent | 分支名 | 基于 |
|-------|--------|------|
| Agent A | `feature/m1-models` | `main` |
| Agent B | `feature/m2-dataservice` | `feature/m1-models` |
| Agent C | `feature/m3-viewmodels` | `feature/m2-dataservice` |
| Agent D | `feature/m4-m5-customers-channels` | `feature/m3-viewmodels` |
| Agent E | `feature/m6-projects` | `feature/m3-viewmodels` |
| Agent F | `feature/m7-quotes` | `feature/m3-viewmodels` |
| Agent G | `feature/m8-excel-import` | `feature/m3-viewmodels` |
| Agent H | `feature/m9-m10-search-archive` | `feature/m3-viewmodels` |
| Agent I | `feature/m11-shared-components` | `main` |

---

## 七、验证环境就绪

全部配置完成后，执行以下检查：

- [ ] macOS target ⌘B 编译通过
- [ ] iOS target ⌘B 编译通过
- [ ] CloudKit Dashboard 可访问，6 个 Record Type 已创建
- [ ] `import CloudKit` 在任意 Swift 文件中无编译错误
- [ ] Agent G 专属：`import CoreXLSX` 在 macOS target 中无编译错误
- [ ] 已阅读 `docs/COLLABORATION.md` 全文（SSOT）
- [ ] 已按 CLAUDE.md §0.1 确定任务类型并完成对应的阅读路径

---

> **维护说明**：本文档随项目基础设施变更而更新。新增依赖、配置变更、Xcode 版本升级等均须同步修订本文档。
