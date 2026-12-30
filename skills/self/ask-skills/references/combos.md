# Skill 组合拳

本仓库中的实用技能链路，按触发场景分组。每条链路以可执行或可验证的产物收尾，不产出会过期的文档。路由入口见 [`../SKILL.md`](../SKILL.md)。

工作假设来源：[@object_nullll 的推文](https://x.com/object_nullll/status/2136061206121402791)（转引 @dotey：给 Agent 问题定义、验收标准、验证方法；代码是唯一真相；文档很快过期；小步增量；团队规范落在项目里，不靠每人全局装 skill）。

## 1. 单次任务的轻量验证环（替代 plan/SDD）

1. `/skill:in-your-own-words` — 复述目标与问题。
2. `/skill:sharpen` — 加深任务，逼出验收标准与外部证据。
3. `/skill:tdd` — 先与用户确认 seam，再写失败测试。
4. `/skill:show-me-your-work` — 用 TSV 记录决策与证据路径。
5. `/skill:blast-radius` — 运行真实代码，只证明改动安全所依赖的那一个事实。
6. `/skill:interrogate` — 只保留经执行复现的对抗式发现。
7. `/skill:code-review`（Standards + Spec 双轴）→ `/skill:verify-findings` → `/skill:pr`。

代价：小改动会因 `tdd` 的 seam 确认多一次交互。收益：不产出会过期的 spec 文档。

## 2. 把验证方法变成项目资产

1. `/skill:create-verification-skill` — 生成项目本地 `.agents/skills/verify-*/`、feature map、harness。
2. `/skill:maintain-verification-skill` — 随应用变化审计 feature map；只改 skill 目录。
3. `/skill:build-the-lever` — 手工步骤第二次重复时，做成确定性脚本。
4. `/skill:idempotent-operations` — 脚本在未变化状态上重跑应报告“无变更”。
5. `/skill:correct` + `/skill:no-prose` — 把重复纠正编码成 lint/类型/测试，删除对应 prose，在 AGENTS.md 保留规则表。

代价：首版 harness 覆盖不全，需要定期维护。收益：验收标准变成任何人可执行的运行文件。

## 3. 仓库规范与会话教训回流

1. `/skill:setup-repo` — issue tracker、triage 标签、`GLOSSARY.md` + `docs/adr/`、`CODING_STANDARDS.md`。
2. `/skill:no-prose` — 把 AGENTS.md/CLAUDE.md 压缩到检查项抓不住的判断规则。
3. `/skill:reflect` — 把会话纠正路由回 skill 修改（需批准；库级 skill 走 `my-skills-maintenance`）。
4. `/skill:reconcile` — 交付总结/ADR/spec 前核验事实与忠实度。
5. `/skill:de-slop` / `/skill:technical-writing` — 去掉写给人和 Agent 的文本中的模板腔。

## 4. 性能与数字主张审查

`/skill:benchmark-checklist` → `/skill:show-me-your-work` → `/skill:technical-writing` → `/skill:reconcile`

触发：声称“快了 X%”、做回归判断、选库或选配置。`benchmark-checklist` 要求先写可发布的结论句与决策阈值，检查噪声底与限速点；对外使用前用 `reconcile` 核验数字。

## 5. 大而模糊的任务替代重 Plan

`/skill:figure-it-out` → `/skill:prototype` → `/skill:tdd` → `/skill:interrogate` → `/skill:show-me-your-work`

触发：任务大到装不进一个会话，但不想走重文档路线。`figure-it-out` 先写可证伪的完成条件与分阶段 playbook；`prototype` 只回答一个设计问题；每单元按 `tdd` 落测试。

## 6. 存量代码理解与跨会话接管

`/skill:how` / `/skill:why` → `/skill:recall` → `/skill:handoff` → `/skill:ketchup`

触发：接手陌生子系统、遇到“之前试过”、长会话中断后换新会话。`how` 解释机制，`why` 拉取 PR/issue/历史证据，`recall` 重建最近上下文，`handoff` 压成交接文档，`ketchup` 列出待决定项。

## 7. 会话教训 → 环境改进

`/skill:retro` → `/skill:pi-session-search` → `/skill:correct` → `/skill:no-prose` → `/skill:reflect` → `/skill:writing-for-agents`

触发：同一类错误反复出现，或想复盘一个会话。`retro` 从会话日志找导航、检查、规范与工具开销方面的改进点；`correct` 把重复纠正提升为 lint/类型/测试。

## 8. 故障排查

`/skill:diagnosing-bugs` → `/skill:how` → `/skill:why` → `/skill:blast-radius` → `/skill:interrogate`

触发：难复现的 bug、性能回归、影响面不确定。`blast-radius` 用执行证明安全依赖的那一个事实；`interrogate` 用执行确认修复有效。

## 9. 安全审查与不变量固化

`/skill:security-audit`（Diff review 工作流）→ `/skill:blast-radius` → `/skill:typescript-best-practices` → `/skill:correct`

触发：变更触及鉴权、外部输入、文件系统或网络边界。`security-audit` 的 Diff review 只报告本次 diff 引入、且跨越真实信任边界的问题；`typescript-best-practices` 把不变量写进类型；`correct` 把重复出现的边界错误固化成检查。

## 10. UI 与对外文案打磨

`/skill:prototype`（UI 分支）→ `/skill:ui-visual-polish` → `/skill:kill-ai-slop` → `/skill:de-slop` → `/skill:create-verification-skill`

触发：页面有模板感、文案有 AI 味、新界面要上线。`prototype` 明确保持为一次性原型；`create-verification-skill` 补上用户视角的驱动验证。

## 11. 发布与仓库维护（本仓库自身）

- 发布：`/skill:pr` + `/skill:npm-release` + `/skill:write-release-notes` + `/skill:reconcile`。
- 维护：`/skill:my-skills-maintenance` + `/skill:my-pi-extension-maintenance` + `/skill:reflect` + `/skill:writing-for-agents`。
- 路由：`/skill:ask-skills`、`/skill:ask-matt`。

## 不作为默认

`/skill:to-spec` → `/skill:to-tickets` → `/skill:wayfinder` → `/skill:implement-spec` 是重 SDD 形态链路。只在工作跨多个会话或多个 Agent 且需要交接时使用；多数接力场景用 `/skill:recall` + `/skill:handoff` + `/skill:ketchup`。

## 待确认

- 组合在真实任务上的效果**未验证**。确认方法：每条链路挑一个真实任务试跑，记录耗时、返工次数与拦截的问题数。
