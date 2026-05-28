# M1 — Models 层验收清单

> Agent 开发 Models 前阅读本文档明确目标。开发完成后逐项自检。全部 ✅ 方可提交。

## M1.1 Account 模型
- [ ] `full_name`、`short_name` 非空校验
- [ ] `init(record: CKRecord)` 正确解析所有字段
- [ ] `toRecord() -> CKRecord` 正确写入所有字段
- [ ] UUID、Date 类型映射正确
- [ ] 可选字段正确处理 NULL 情况
- [ ] 时间戳取自 `CKRecord.creationDate` / `CKRecord.modificationDate` 系统字段（禁止 `Date()`）

## M1.2 Channel 模型
- [ ] `name` 非空校验
- [ ] CKRecord 互转正确
- [ ] 时间戳取自 `CKRecord.creationDate` / `CKRecord.modificationDate` 系统字段（禁止 `Date()`）

## M1.3 Project 模型
- [ ] `name` 非空，`customer_text`/`customer_id` 可空
- [ ] `is_archived` 默认 false
- [ ] `archived_customer_name`/`archived_customer_short` 可空
- [ ] CKRecord 互转正确
- [ ] 时间戳取自 `CKRecord.creationDate` / `CKRecord.modificationDate` 系统字段（禁止 `Date()`）

## M1.4 ProjectChannel 模型
- [ ] `project_id`/`channel_id` 非空
- [ ] `archived_channel_name` 可空
- [ ] CKRecord 互转正确
- [ ] 时间戳取自 `CKRecord.creationDate` 系统字段（禁止 `Date()`）

## M1.5 Version 模型
- [ ] `type` 枚举正确（ESTIMATE / QUOTATION）
- [ ] `total_amount` Decimal 精度正确
- [ ] `attachment_path` 可空
- [ ] `quotation_number` 可空，仅 QUOTATION 有值
- [ ] `quotation_date` 可空，仅 QUOTATION 有值
- [ ] `updated_at` 恒等于 `created_at`（版本只增不删，无更新操作，`CKRecord.modificationDate` 恒等于 `creationDate`；DATABASE.md §1.5）
- [ ] CKRecord 互转正确（时间戳取自 `CKRecord.creationDate` / `CKRecord.modificationDate` 系统字段）

## M1.6 QuotationItem 模型
- [ ] 所有金额字段（`unit_price`、`total_price`、`group_total_price`）Decimal 精度正确
- [ ] `parent_item_id` 可空，自引用 FK 用于主产品/子项层级
- [ ] `product_name` 主产品行非空，子项行为 NULL
- [ ] `specification`（产品型号）主产品行有值，子项行为 NULL
- [ ] `description`（产品说明）每行独立，子项行以此为标识
- [ ] `unit`（单位）可空
- [ ] `remark`（产品备注）可空
- [ ] `group_total_price` 仅主产品行有值，子项行为 NULL
- [ ] `sort_order` 默认 0
- [ ] `created_at` 非空，取自 `CKRecord.creationDate` 系统字段（CloudKit 自动维护）
- [ ] CKRecord 互转正确处理层级（`parent_item_id` 引用）
