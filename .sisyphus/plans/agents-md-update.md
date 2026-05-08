## Plan Generated: AGENTS.md Chinese Compact Update

**TL;DR**: 以最小化、可执行的中文要点更新 AGENTS.md，聚焦当前仓库中明确缺失的 instruction 资源，以及对未来 OpenCode 会话的直接帮助点。

## Context
- 当前仓库核心文档为 AGENTS.md，指引会话与执行约定。
- 已发现的知识点：AGENTS.md 存在于根目录，表述项目概览、技术栈、文件约定、目录结构、UI 标准、领域模型、页面模版、快速命令等。
- 明确缺失的 instruction 资源（可能影响后续 OpenCode 会话的完整性）：CLAUDE.md、.cursor/rules/、.cursorrules、.github/copilot-instructions.md、opencode.json、根目录 package.json。

## Work Objectives
- Core Objective: 提供一个极简可执行的 AGENTS.md 更新版本，聚焦缺失资源的显性提醒与引用点，确保后续执行阶段不依赖未公开的文档。
- Deliverables:
  - .sisyphus/drafts/agents-md-compact-instructions.md（中文极简版缺失项清单，逐项以‘是’标注需要的帮助）
  - .sisyphus/plans/agents-md-update.md（决策完成的执行计划，包含下一步行动、验证与完结条件）
- Definition of Done:
  - 所有直接影响 OpenCode 会话执行的缺失项以清晰句式列出，且无模糊项。
  - Plan 文件包含清晰的执行路径和可执行的后续步骤，不需要额外询问用户即可推进。

## Technical Decisions
- 采用“缺失项清单 + 下一步行动”的极简格式，优先级对齐到不可忽视的风险点。
- Draft 设计为中文短句，每条仅回答一个“是否需要帮助”的判断，帮助后续快速扫描与执行。
- Mutability：暂不修改仓库现有代码，只增加 draft/plan 文件，确保可追溯与审阅。

## Research Findings (summary)
- 已定位关键缺失项清单：CLAUDE.md、.cursor/rules/、.cursorrules、.github/copilot-instructions.md、opencode.json、根目录 package.json。
- AGENTS.md 是现阶段的核心指南源，后续更新需与之保持一致性。

## Open Questions
- 是否需要将缺失项的占位文档（如 CLAUDE.md）以模板形式快速创建，以便团队按计划填充？
- 是否需要扩展对 OpenCode 的引用规范（在 AGENTS.md 内部加入外部链接/引用格式示例）？

## Scope Boundaries
- IN: 本次更新聚焦缺失项的明确标记和占位计划，便于后续填充。
- OUT: 任何对现有代码的修改、构建、测试或实现工作。

## Next Actions (Immediate)
- 生成并审阅 .sisyphus/drafts/agents-md-compact-instructions.md（包含缺失项清单，格式符合“是”判断）。
- 生成 .sisyphus/plans/agents-md-update.md，明确执行路径与验收标准。
- 等待你对下一步是直接执行还是进行高精度评审（Momus）后再执行的选择。

Plan saved to: .sisyphus/plans/agents-md-update.md
