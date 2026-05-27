# M7 — 报价/版本视图验收清单

> Agent 开发报价/版本 UI 前阅读本文档明确目标。开发完成后逐项自检。全部 ✅ 方可提交。

## 模糊报价
- [ ] 在 project_channel 下可手动追加 ESTIMATE
- [ ] 输入总金额（必填）、备注（可选）
- [ ] macOS 和 iOS 端均支持

## 版本列表
- [ ] 按 (created_at ASC, id ASC) 排序
- [ ] ESTIMATE 和 QUOTATION 混合展示
- [ ] ESTIMATE 显示"模糊报价"标签（次要文字样式），QUOTATION 显示"精确报价单"标签（主要文字样式 + 附件图标）（FUNC_SPEC §5.2 类型视觉区分）
- [ ] 每个版本显示：类型、时间、总金额、备注

## 精确报价查看
- [ ] 可展开查看产品明细列表（quotation_items）；明细为空时显示"无产品明细"
- [ ] macOS 端主产品可展开/折叠查看子项明细（E25）
- [ ] iOS 端扁平展示产品列表但保留视觉层级（缩进/分组，E25）
- [ ] 提供原始 Excel 下载按钮
- [ ] 精确报价产品明细 `total_price` 展示 Excel 原始值，不重新计算 `unit_price * quantity`
- [ ] 主产品行展示 `group_total_price`（产品组总价），子项行不展示
- [ ] 版本只读，无编辑/删除入口
- [ ] iOS 端下载附件前检查同步状态
