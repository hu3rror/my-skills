---
name: ask-skills
description: 把当前任务路由到本技能库中合适的技能或组合链路。
disable-model-invocation: true
---

# Ask Skills

为当前任务选技能：给首技能，需要时给组合链路。只做路由，不执行；描述某技能前先读它的 `SKILL.md`。

## 判定步骤

1. 用任务的动词与对象匹配下方技能清单。例：审 diff → `/skill:code-review`，写交接 → `/skill:handoff`，性能回归判定 → `/skill:benchmark-checklist`。
2. 任务含多个动作或命中下方“组合触发表”时，读 [`references/combos.md`](references/combos.md)，按其中顺序给出链路。
3. 两个技能都像时，取最贴近用户明示意图的作首技能，另一个作备选或链路第二步。
4. 没有技能匹配动词与对象时，明说无合适技能并给最接近的一项；非工程任务不路由。
5. 输出：首技能的 `/skill:<name>` 命令、链路顺序（如有）、一个备选（如有）、首技能会让你先做的第一件事。

## 组合触发表（顺序见 references/combos.md）

| 触发 | 链路入口 |
|---|---|
| 复述目标、开工前对齐 | in-your-own-words |
| 任务模糊或太浅 | sharpen |
| 审 diff 并写 PR | code-review |
| 核验 code-review 报告并决定修复 | verify-findings |
| 性能或数字主张 | benchmark-checklist |
| 大而模糊的任务 | figure-it-out |
| 安全 diff 审查 | security-audit |
| 难复现 bug 或性能回归 | diagnosing-bugs |
| 确认修复影响面 | blast-radius |
| 换会话交接 | handoff |
| 恢复上次上下文 | recall / ketchup |
| 复盘并固化教训 | retro |
| 建项目本地验证技能 | create-verification-skill |
| 页面模板感或 AI 味文案 | kill-ai-slop |
| 写发布说明并发布 npm | write-release-notes |
| 技能库维护 | my-skills-maintenance |
| AGENTS.md 里的重复说明 | no-prose |

## 技能清单

- 澄清与定义：`/skill:grill-me` `/skill:grilling` `/skill:sharpen` `/skill:in-your-own-words` `/skill:reframe` `/skill:wait-what`
- 设计：`/skill:domain-modeling` `/skill:codebase-design` `/skill:prototype` `/skill:app-icon-craft`（仅应用图标）
- 大型工作与调研：`/skill:wayfinder` `/skill:figure-it-out` `/skill:research`
- 实现：`/skill:implement` `/skill:tdd` `/skill:correct` `/skill:typescript-best-practices` `/skill:build-the-lever` `/skill:idempotent-operations` `/skill:no-comments` `/skill:no-prose`
- 验证与排查：`/skill:create-verification-skill` `/skill:maintain-verification-skill` `/skill:create-formal-verification-skill` `/skill:maintain-formal-verification-skill` `/skill:benchmark-checklist` `/skill:blast-radius` `/skill:interrogate` `/skill:show-me-your-work` `/skill:diagnosing-bugs`
- 评审与交付：`/skill:code-review` `/skill:verify-findings` `/skill:pr` `/skill:security-audit` `/skill:triage`
- 会话与状态：`/skill:handoff` `/skill:ketchup` `/skill:recall` `/skill:reflect` `/skill:pi-session-search`
- 写作与表达：`/skill:technical-writing` `/skill:writing-for-agents` `/skill:de-slop` `/skill:kill-ai-slop` `/skill:ste` `/skill:teach` `/skill:ui-visual-polish` `/skill:create-readme` `/skill:zh-encoding` `/skill:reconcile`
- 仓库与运维：`/skill:setup-repo` `/skill:setup-coding-standards` `/skill:setup-matt-pocock-skills` `/skill:my-skills-maintenance` `/skill:my-pi-extension-maintenance` `/skill:npm-release` `/skill:write-release-notes`
- 其他与路由：`/skill:ask-skills` `/skill:ask-matt` `/skill:improve-codebase-architecture` `/skill:retro` `/skill:how` `/skill:why`
- 仅在你明确要书面 spec、tickets 或跨会话多 Agent 交接时：`/skill:to-spec` `/skill:to-tickets` `/skill:grill-with-docs` `/skill:implement-spec`

## 规则

- 描述技能前先读目标 `SKILL.md` 与其相关 reference。
- 技能增删或改名时同步本清单与触发表；过期路由是维护缺陷。
- 只推荐清单内的现存技能。
