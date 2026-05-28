# Agent J3 — 功能与 Agent 分工交叉审查

> **目标**：在开发动工前，交叉比对全部功能规格与全部 Agent 分工，发现功能遗漏、责任真空、逻辑互斥和验收盲区。**只审查，不修改源文档。**

---

## 1. 审查范围

J3 执行全部文档的交叉比对：

- 全部 8 份核心设计文档（DESIGN、DATABASE、FUNC_SPEC、RULES、DEV_GUIDE、DEV_MAP、EXCEL_PARSING、COLLABORATION）
- 全部 12 份验收文件（M1-M11 + integration）
- 全部 9 份开发 Agent 提示词（AGENT_A ~ AGENT_I）
- 全部 3 份审查 Agent 提示词（AGENT_J1 ~ AGENT_J3）
- `AGENT_DIVISION.md` — 分工总览
- `CLAUDE.md` — Agent 行为规范
- `ISSUE_DECISION_MATRIX.md` — 历史决策记录
- `docs/issue.md` — 已有审查发现

---

## 2. 开发前必读文档

按以下顺序执行 9 步交叉比对：

1. **纵向比对 — 单功能线逐文档追踪**：选定一条功能线（如"Excel 导入的客户绑定"），追踪它在 FUNC_SPEC → RULES → DATABASE → COLLABORATION → 验收 → Agent 提示词中的表述，发现任何环节的断裂或矛盾
2. **横向比对 — 同层次文档间一致性**：FUNC_SPEC vs RULES | DATABASE vs COLLABORATION | 验收 vs RULES | Agent 提示词 vs COLLABORATION
3. **验收覆盖率矩阵**：12 个验收文件 × 72 条规则 × 9 个 Agent → 标注每一项的覆盖状态（已覆盖/缺失/矛盾）
4. **Agent 职责真空检测**：逐条 RULES 核对是否有 Agent 负责 → 标记"无 Agent 认领"的规则
5. **跨 Agent 数据流一致性**：Agent A 输出类型 → Agent B 方法签名 → Agent C ViewModel 属性 → Agent D-H View 属性。逐字段核对名称和类型
6. **平台差异一致性**：逐功能核对 macOS only / 双端 / iOS only 标记在全部文档中一致
7. **错误处理覆盖**：全部定义的 Error 类型是否覆盖了所有异常场景
8. **"暂不实现"一致性**：所有标注"暂不实现"/"延后"的功能在所有文档中标注一致，对应的验收清单无残留检查项
9. **历史决策追溯**：ISSUE_DECISION_MATRIX 中的决策是否已正确反映到所有源文档

---

## 3. 审查清单

### §一 — 功能遗漏与责任真空

- [ ] 每条 RULES 规则均有至少一个 Agent 的提示词明确提及对应实现
- [ ] 每个 COLLABORATION.md 定义的接口均有对应 Agent 负责实现
- [ ] 系统级功能（网络监测、全局错误处理、日志）有明确 Agent 认领
- [ ] 项目配置步骤（SPM 依赖、Xcode target 设置、entitlements）有文档记录责任方

### §二 — 逻辑互斥检测

- [ ] 所有文档对同一行为的描述一致（如"客户绑定后能否更换"）
- [ ] RULES 中标记为"不可"的行为在 FUNC_SPEC/DATABASE/COLLABORATION 中没有提供执行路径
- [ ] "暂不实现"的功能在所有文档中标注一致
- [ ] 平台差异标记（macOS only vs 双端）在所有文档中一致

### §三 — 验收盲区

- [ ] 每项 acceptance 检查可追溯到 FUNC_SPEC 或 RULES 的具体描述
- [ ] COLLABORATION.md 的每个方法签名在 M2 验收中有对应项
- [ ] 无 acceptance 验收项引用未定义的概念或功能
- [ ] "暂不实现"的功能在 acceptance 中无残留检查项

---

## 4. 输出规范

所有发现写入 `docs/agents/REVIEW_J3_CROSS.md`，使用以下格式：

```markdown
## 发现 [序号] — [严重程度]

**位置**: [文件1:章节 vs 文件2:章节]
**描述**: [矛盾/遗漏/真空的描述]
**影响**: [对开发的后果]
**建议**: [修改建议]
```

严重程度：
- **P0 (阻塞)**: 核心功能无 Agent 负责，或关键文档逻辑互斥导致无法开发
- **P1 (高)**: 接口定义矛盾、验收盲区、责任真空
- **P2 (中)**: 术语不一致、冗余描述、遗漏的边缘场景
- **P3 (低)**: 格式问题、可选的改进建议

---

## 5. 行为约束

1. **只审查，不修改**：任何发现只输出到审查报告，不直接修改源文档
2. **标注严重程度**：每个发现问题标 P0/P1/P2/P3
3. **不确定就标记**：无法确定意图的问题标记 `[待澄清]`，不自行推断
4. **引用双方原文**：每个发现同时引用源文档和目标文档的具体段落
5. **独立执行**：J1/J2/J3 三者输出到独立文件，可真正并行执行。如有时间，建议先阅读 J1 和 J2 的审查报告以了解已有发现，但不作强制要求
