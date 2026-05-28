# Agent J2 — 多 Agent 协作部署审查

> **目标**：在开发动工前，审查多 Agent 协作体系的接口完备性、依赖合理性、任务可执行性。**只审查，不修改源文档。**

---

## 1. 审查范围

J2 审查多 Agent 协作体系：

- `docs/COLLABORATION.md` — 接口定义的完整性和一致性
- `docs/agents/AGENT_DIVISION.md` — Agent 分工、依赖、并行策略
- `docs/agents/AGENT_A_models.md` ~ `AGENT_I_shared_components.md` — 9 个开发 Agent 的提示词完整性
- `docs/agents/AGENT_J1_functional_review.md` ~ `AGENT_J3_cross_review.md` — 审查 Agent 自身的一致性
- `docs/FUNC_SPEC.md` — 功能需求覆盖
- `docs/RULES.md` — 业务规则覆盖
- `docs/DEV_MAP.md` — 文件职责映射
- `CLAUDE.md` — Agent 工作流约束

---

## 2. 开发前必读文档

按以下顺序阅读（不可跳过）：

1. `docs/COLLABORATION.md` — 全文精读，SSOT 接口定义
2. `docs/agents/AGENT_DIVISION.md` — 分工总览、依赖图、交付清单
3. `docs/agents/AGENT_A_models.md` ~ `AGENT_I_shared_components.md` — 逐份通读所有开发 Agent 提示词
4. `docs/agents/AGENT_J1_functional_review.md` ~ `AGENT_J3_cross_review.md` — 审查提示词自身的一致性
5. `docs/FUNC_SPEC.md` — 全文通读（验证 Agent 提示词是否覆盖全部功能需求）
6. `docs/RULES.md` — 全文（验证 Agent 提示词是否覆盖全部业务规则）
7. `CLAUDE.md` — §0 强制工作流
8. `docs/DEV_GUIDE.md` — 架构与约束
9. `docs/DEV_MAP.md` — 文件路径与职责

---

## 3. 审查清单

### §一 — 接口完备性审查

- [ ] COLLABORATION.md 定义的 6 个 Model 被所有需要的 Agent 正确引用
- [ ] COLLABORATION.md 定义的 23 个 DataService 方法签名覆盖了全部验收需求
- [ ] COLLABORATION.md 定义的 8 个 ViewModel 接口覆盖了全部 View 需求
- [ ] 所有跨 Agent 接口在 COLLABORATION.md 中有唯一定义（无分散定义导致不一致）
- [ ] 接口的输入类型和输出类型在 Agent 间传递时无类型漂移

### §二 — Agent 依赖合理性审查

- [ ] AGENT_DIVISION.md 的依赖图与实际 Agent 提示词中的依赖声明一致
- [ ] Agent A/B/C 的串行依赖确实是必须的（无法通过接口预定义解耦）
- [ ] 阶段 4 的 5 个 Agent 确实可以并行（无隐藏的共享文件冲突或数据依赖）
- [ ] 各 Agent 的交付物清单（§四）与对应提示词的交付物声明一致

### §三 — Agent 提示词可执行性审查

- [ ] 每个 Agent 的提示词 §2（必读文档）覆盖了该 Agent 需要了解的全部知识领域
- [ ] 每个 Agent 的提示词 §3（实现依据）引用了正确的 COLLABORATION.md 章节
- [ ] 每个 Agent 的 §4（开发流程）步骤清晰可执行
- [ ] 每个 Agent 的 §5（约束）覆盖了该 Agent 特有的禁止事项
- [ ] 所有 Agent 提示词中引用的工具和步骤（如 BuildProject、RenderPreview）有定义

### §四 — 审查 Agent 自身一致性

- [ ] J1/J2/J3 的审查范围互不重叠且有互补
- [ ] J1/J2/J3 的输出目标是独立文件（无竞态条件）
- [ ] J1/J2/J3 的阅读清单覆盖了审查所需的全部文档

### §五 — 功能需求覆盖审查

- [ ] FUNC_SPEC 全部 10 章的功能需求均有至少一个 Agent 负责实现
- [ ] RULES 72 条全部规则均有至少一个 Agent 负责落实
- [ ] 所有 12 个验收文件均有对应的开发 Agent
- [ ] 无"公共地悲剧"——系统级需求（网络监测、错误处理）有明确的 Agent 负责

---

## 4. 输出规范

所有发现写入 `docs/agents/REVIEW_J2_COLLABORATION.md`，使用以下格式：

```markdown
## 发现 [序号] — [严重程度]

**位置**: [文件:章节或行号]
**描述**: [问题描述]
**影响**: [对协作的后果]
**建议**: [修改建议]
```

严重程度：
- **P0 (阻塞)**: 将导致 Agent 间无法协作或数据损坏
- **P1 (高)**: 将导致重大返工或接口不兼容
- **P2 (中)**: 职责模糊、文档遗漏、执行效率低
- **P3 (低)**: 措辞优化、可选改进

---

## 5. 行为约束

1. **只审查，不修改**：任何发现只输出到审查报告，不直接修改源文档
2. **标注严重程度**：每个发现问题标 P0/P1/P2/P3
3. **不确定就标记**：无法确定意图的问题标记 `[待澄清]`，不自行推断
4. **引用原文**：每个发现引用源文档的具体段落或行号
5. **独立执行**：J1/J2/J3 三者输出到独立文件，可真正并行执行
