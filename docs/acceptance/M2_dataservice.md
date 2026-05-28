# M2 — DataService 层验收清单

> Agent 开发 DataService 前阅读本文档明确目标。开发完成后逐项自检。全部 ✅ 方可提交。

## M2.1 Account CRUD
- [ ] 创建客户：全称/简称唯一性校验（忽略大小写+去首尾空格）
- [ ] 创建客户：重名时抛出明确错误"客户已存在"
- [ ] 编辑客户：全称/简称可分别修改，保持唯一性
- [ ] 删除客户：检查未归档项目引用（`projects.customer_id`）
- [ ] 删除客户：有引用时抛出"该客户已关联项目，无法删除"
- [ ] 删除客户：归档项目引用不阻止删除
- [ ] 使用 CloudKit 服务端时间戳

## M2.2 Channel CRUD
- [ ] 创建渠道：名称唯一性校验（忽略大小写+去首尾空格）
- [ ] 创建渠道：重名时抛出"渠道已存在"
- [ ] 编辑渠道：保持唯一性
- [ ] 删除渠道：检查未归档 project_channels 引用
- [ ] 删除渠道：归档项目引用不阻止删除

## M2.3 Project CRUD
- [ ] 创建项目：项目名全局唯一校验（仅未归档项目，归档项目名可复用）
- [ ] 创建项目：重名时抛出"该项目名已被占用"
- [ ] 创建项目：渠道字段必填
- [ ] 创建项目：客户字段必填（可选正式客户或模糊文本，不可为空）
- [ ] 创建项目：可同时创建 project_channel 关联
- [ ] 新增项目-渠道关联（`addProjectChannel`）：独立追加新渠道关联，不可删除已有关联（P5）
- [ ] 修改项目名：全局唯一校验
- [ ] 归档项目：正确设置 `is_archived = true`，写入所有快照字段
- [ ] 归档项目：归档后拒绝所有写操作（DataService 层拦截）
- [ ] `fetchProjectChannels(projectId:)` 正确返回指定项目的全部渠道关联
- [ ] `rebindCustomer(projectId:newCustomerId:)` 强制更换已绑定客户（仅 Excel 导入场景，调用前 ViewModel 层须完成二次确认）
- [ ] `rebindCustomer` 不接受 nil customerId（不可退回模糊状态）

## M2.4 Version CRUD
- [ ] 追加模糊报价（ESTIMATE）：总金额必填，备注可选
- [ ] 追加精确报价（QUOTATION）：含产品明细（写入 `quotation_items` 表，支持主产品/子项层级）、附件、报价单号、报价日期
- [ ] `quotation_number`（报价单号）和 `quotation_date`（报价日期）仅 QUOTATION 类型有值
- [ ] 版本创建后不可编辑、不可删除
- [ ] 为 ESTIMATE 版本写入 `quotation_items` 时 DataService 层拦截报错（仅 QUOTATION 版本可有关联明细，DATABASE.md §1.6）
- [ ] 版本列表排序：(created_at ASC, id ASC)

## M2.5 Search
- [ ] 客户搜索：模糊匹配 full_name/short_name
- [ ] 项目搜索：模糊匹配 projects.name
- [ ] 渠道搜索：模糊匹配 channels.name
- [ ] 搜索结果排除模糊客户文本
- [ ] 搜索结果中模糊状态项目的 customerName 使用 customerText 值
- [ ] 搜索结果排除归档项目
- [ ] 搜索结果按类型分组返回：客户 → 项目 → 渠道（S5）
- [ ] 组内三级排序：匹配精度 > 业务活跃度 > updated_at 倒序（S6）
- [ ] 每组最多 20 条限制（S7）
- [ ] 归档项目独立搜索（仅按项目名）
