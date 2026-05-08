# Draft: AGENTS.md Update

## Requirements (confirmed)
- Compact instruction file that helps future OpenCode sessions avoid mistakes and ramp up quickly.
- Every line should answer: "Would an agent likely miss this without help?" If not, leave it out.
- Emphasize read-only planning, parallel exploration by agents, and no routine mutating actions during planning.
- 选择方式：采用标准模式（Standard mode），在现有计划生成流程下平衡输出量与成本。
- 这意味着后续输出仍包含草案与正式计划，但会避免过度冗余信息，以降低 token 使用量。
- Preserve the repo’s current structure and align with existing instruction sources when present.

## Research Findings (from Phase 0/1 exploration)
- Found: AGENTS.md at path /Users/zhangyongwei/Documents/AI/product/AGENTS.md
- Not Found in local repo: CLAUDE.md, .cursor/rules/, .cursorrules, .github/copilot-instructions.md, opencode.json
- The AGENTS.md file describes agent workflows (explore, librarian), parallel tasking, and the preference for executable sources of truth over prose.
- The repository is not a git repo in this environment, which may influence workflow guidance but not the planning content.
- Snapshot available for AGENTS.md (first ~2000 chars) indicating current content emphasizes agent-based planning and recommended patterns for tool use.
- Key alignment: AGENTS.md content matches the repo’s planning/documentation purpose (planning hub, OpenCode workflow).
- Observed gap: absence of multiple external instruction sources; plan should note missing sources and propose acquisition or local placeholders if needed.

## Open Questions (Decision Needed)
- Do you want me to search beyond the local repository for missing instruction sources (CLAUDE.md, .cursor/rules, .cursorrules, copilot-instructions.md, opencode.json) via remote refs or specified sources, or proceed with local-only planning?
- If those files are required, should we add placeholder entries to AGENTS.md noting their absence and propose a plan to acquire them?
- Should AGENTS.md reflect a planned process to fetch external docs or create local equivalents for the planning workflow?
- Do you want a cross-reference section that maps AGENTS.md guidelines to the repository’s actual file layout (e.g., pages/, .opencodes/skills/), and to the recommended agent usage pattern?

## Proposed Content Outline for the Updated AGENTS.md
- Overview: Purpose of AGENTS.md in this repo and how OpenCode sessions should use it.
- Immediate workflow: Step-by-step for an agent-led planning session (explore -> librarian -> metis -> plan).
- Command patterns: Exact commands to invoke agents (e.g., task(subagent_type="explore", ...)) and expected outputs.
- Mutations policy: What can be mutated during planning (only drafts, plan scaffolds; no source edits).
- Source of truth: How to handle executable config and docs and what to trust when conflicts arise.
- Missing artifacts: What to do if CLAUDE.md, opencode.json, etc., are not present locally.
- QA and guardrails: The governance for plan generation (Metis, Momus, etc.) and what to verify.
- Appendix: Quick reference to repo structure and critical paths.

## Next Steps
- Create/update AGENTS.md content to reflect the above outline.
- If you approve, generate a plan document .sisyphus/plans/agents-md-update.md and proceed with a formal plan generation workflow.

## Draft Decision Log
- Assumptions: None beyond current repository state.
- Known gaps: Missing external instruction sources; need confirmation on how to proceed.
