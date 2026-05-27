# M3 — ViewModels 层验收清单

> Agent 开发 ViewModel 前阅读本文档明确目标。开发完成后逐项自检。全部 ✅ 方可提交。

## M3.1 通用要求
- [ ] 所有 ViewModel 使用 `@Observable` 宏（Swift 5.9+），不使用 Combine 的 `@Published`
- [ ] ViewModel 通过 `DataService` actor 访问数据，不直接引用 CloudKit
- [ ] 所有异步操作使用 `async/await`，正确处理 `Task` 生命周期
- [ ] 错误状态通过 `@Observable` 属性暴露给 View，不静默吞异常

## M3.2 CustomerListViewModel
- [ ] 客户列表加载、搜索过滤
- [ ] 创建客户：调用 `AccountService.createAccount`，处理"客户已存在"错误
- [ ] 编辑客户：调用 `AccountService.updateAccount`，处理重名冲突
- [ ] 删除客户：调用 `AccountService.deleteAccount`，捕获引用检查错误

## M3.3 ChannelListViewModel
- [ ] 渠道列表加载、搜索过滤
- [ ] 创建/编辑/删除渠道，处理"渠道已存在"和引用检查错误

## M3.4 ProjectViewModel
- [ ] 项目创建：客户绑定状态机正确（模糊→确定单向不可逆）
- [ ] 项目编辑：已绑定客户字段只读，可新增渠道关联不可删除
- [ ] 归档项目：二次确认 → 写入快照字段 → UI 切换只读模式

## M3.5 QuoteViewModel
- [ ] 版本列表排序 `(created_at ASC, id ASC)`
- [ ] 模糊报价追加：总金额必填校验
- [ ] 精确报价查看：产品明细展开、附件下载状态处理

## M3.6 ExcelImportViewModel（仅 macOS）
- [ ] 5 步保存顺序正确：项目 → 客户绑定 → 渠道关联 → 创建版本 → 返回
- [ ] 客户更换确认弹窗逻辑（确认/取消分支）
- [ ] 事务边界：任一步失败不产生不完整数据（内存准备 → 批量写入）
- [ ] 红色警告消失逻辑：用户修改客户字段即消失且不重现

## M3.7 SearchViewModel
- [ ] 模糊搜索前缀/包含匹配，不区分大小写
- [ ] 搜索结果三级分组排序（精度 > 活跃度 > updated_at）
- [ ] 每组最多 20 条，折叠查看更多

## M3.8 ArchiveViewModel
- [ ] 归档项目列表加载，独立搜索（仅按项目名）
- [ ] 归档项目详情只读展示（含快照字段）
