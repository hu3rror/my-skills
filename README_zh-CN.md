# my-skills

[English](README.md) | [中文](README_zh-CN.md)

跨 harness 共享的 Agent Skills 聚合仓库：按**上游来源**分目录组织并纳入版本控制，是本机 `~/.agents/skills` 的来源。直接编辑 `~/.agents/skills` 会在下次 `npx skills update` 时被上游覆盖；本仓库是可持续的维护形态（补丁以 fork 语义落在技能文件里）。

## 目录结构（按来源组织）

| 目录 | 来源 | 说明 |
|---|---|---|
| `skills/mattpocock/{engineering,productivity}/<name>/` | [mattpocock/skills](https://github.com/mattpocock/skills) | 25 个技能（engineering 19 + productivity 6）；上游 `in-progress` / `misc` 分类及两个未使用的技能已从 vendor sync 排除（排除项见 `vendor/mattpocock.json`） |
| `skills/kill-ai-slop/<name>/` | [yetone/kill-ai-slop](https://github.com/yetone/kill-ai-slop) | kill-ai-slop（上游路径为 `skill/`，聚合后归一为来源目录） |
| `skills/cloudflare/<name>/` | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | security-audit（来源已溯源，记录于本机 `~/.agents/.skill-lock.json`） |
| `skills/pstack/<name>/` | [cursor/plugins](https://github.com/cursor/plugins)（pstack 插件） | 映射 19 个技能：in-your-own-words、create-verification-skill、maintain-verification-skill、create-formal-verification-skill、maintain-formal-verification-skill、interrogate、blast-radius、correct、show-me-your-work、no-prose、technical-writing、reframe、sharpen、recall、reflect、typescript-best-practices、ketchup、figure-it-out、benchmark-checklist；该 monorepo 内其他未选中的 pstack 技能与插件未映射，vendor sync 不跟踪（unslop 规则目录并入 de-slop；principle-* 技能已并入采纳技能或弃用，不单独提供） |
| `skills/self/<name>/` | 自建 | ask-skills（通用路由，`disable-model-invocation: true`，覆盖全库；任何技能增删改名都必须同步更新）；build-the-lever、idempotent-operations（通用，模型调用）；de-slop（通用；吸收通用 AI-slop 规则目录，带 `disable-model-invocation: true`）、my-skills-maintenance（通用；显式调用（`disable-model-invocation: true`）——聚合仓库维护流程的统一入口——技能纳入、vendor sync、游离技能回收、补丁记录、新鲜度检查、分发、标准基线升级）；write-release-notes（通用，模型调用）；verify-findings（通用，模型调用——核验 code-review 报告并在修复前决定自动修、跳过或交用户决定）；setup-repo（通用，`disable-model-invocation: true`——一次性仓库 setup，驱动 `setup-matt-pocock-skills` 再 `setup-coding-standards`，见 ADR-0005）；npm-release、my-pi-extension-maintenance、pi-session-search、reconcile、no-comments（pi 专属，带 `disable-model-invocation: true`；reconcile 核验完成文本与来源；no-comments 用 pi 的 `subagent` 工具跑内置 `comment-sicko` 角色审计注释；移植自 pstack 的 no-comments，MIT）；ui-visual-polish（通用，`disable-model-invocation: true`）；app-icon-craft（通用，`disable-model-invocation: true`）；setup-coding-standards、zh-encoding |
| `archive/` | — | 不再维护的 `self/` 技能软退役存放处——保留在仓库但**不参与分发**（分发链只扫描 `skills/`，见 [archive/README.md](archive/README.md)）；当前含 web-debug |

**发现深度约束**：`vercel-labs/skills` CLI 的发现规则只约束**技能目录**（含 `SKILL.md` 的目录）的深度——`skills/` 容器下最多三层（`skills/<cat>/<cat>/<name>/`）。本仓库技能目录最深为 `skills/mattpocock/<category>/<name>/`，在规则之内；技能目录内部的辅助文件（`agents/`、`references/`、`scripts/`）不受此限，可再往下嵌套。

## 基线导入

仓库以本机 `~/.agents/skills` 当前快照**逐字节导入**（105 个文件），因而天然携带快照里已有的 4 处基线补丁。相对上游的全部差异（基线补丁与后续补丁）记录为 [`patches/`](patches/) 下的逐补丁记录（放在 `skills/` 之外，不会被分发）；B 类环境备忘见 [`docs/advisory-notes.md`](docs/advisory-notes.md)，各来源 pin/排除项见 [`vendor/`](vendor/README.md)（`self/` 为自建技能，无上游）；上游来源技能已逐文件校验。基线 4 处为：

- `research/SKILL.md`：pi 后台 research agent 完成即推送的机制说明（+2 行）
- `wayfinder/SKILL.md`：research 子代理完成推送的处理方式（+1 行）
- `setup-matt-pocock-skills/issue-tracker-github.md`：`--add-assignee "@me"` 加引号 + Windows PowerShell splatting 警告
- `kill-ai-slop/SKILL.md`：`disable-model-invocation: true`

pi 专属技能（`npm-release`、`my-pi-extension-maintenance`、`pi-session-search`）都在 `skills/self/`；`~/.pi` 不再托管技能副本（迁移见 ticket #5）。

## 安装 / 分发

```bash
# 全局安装进 canonical store（~/.agents/skills）。
# 不要用 --all：它会对本机所有已检测 agent 建链接。
# -a universal 只写 canonical store；单一
# -a 目标会静默退化为 copy 模式（真实目录，非 junction）。
# CLI 版本已 pin（map #26）：请在 my-skills-maintenance 的
# distribute 分支里 bump，绝不要用 unpinned 形式。
npx skills@1.13.1 add hu3rror/my-skills -a universal -s '*' -g -y
```

分发链只写 canonical store，pi 与其它读取标准 Agent Skills 位置的 harness 直接消费，不建任何 per-agent 链接。`-a universal` 只写 canonical store——单一 `-a` 目标会静默退化为 copy 模式（把真实目录写进该 agent 自己的文件夹）；`--all` 会对本机所有已检测 agent 建链接，本仓库不需要，不要用。

## 同步上游

```bash
# 预演：只报告会同步什么、哪些补丁文件被跳过，不写任何文件
node scripts/vendor-sync.mjs --dry-run

# 实际同步：浅克隆各上游，写入 skills/<source>/，跳过补丁记录列出的补丁文件
node scripts/vendor-sync.mjs

# 对上游改动的补丁文件做三方合并（只写入干净且补丁存活的合并结果；
# 有文件需要人工处理时——冲突/变形/被上游采纳/无法取到 pin——以退出码 1 报出)
node scripts/vendor-sync.mjs merge
```

补丁文件（补丁记录 `file:` 集）永不被覆盖；仅当上游自 `vendor/<source>.json` 中记录的 pinned commit 起真正改动过该文件时，才报告为需要合并。`merge` 子命令随后重建每个此类三方合并（`git merge-file`，base = pinned commit），且只在本地补丁机制性存活——改动行完全一致——时才写入结果，把冲突、变形补丁、被上游采纳的补丁、以及无法取到 pin 的情况留给维护者处理。上游删除的文件只报告、不删除，由维护者手动 `git rm`。（旧的 `vendor-sync` 手动工作流在 map #18 迁移时删除——统一技能 `my-skills-maintenance` 是修复入口。）

## 回收游离技能（分发前）

canonical store 是派生目标：直接写进 `~/.agents/skills` 的内容会被下一次分发或更新静默覆盖。每次跑分发链之前——或本地改动过任何技能之后——先跑一次回收（consolidation），把分发链不追踪的内容救回聚合仓库：

- **new stray（新游离技能）**——lock 文件与仓库都没有记录的 store 技能（直接写进 store）——按需复制进仓库：自创内容放 `skills/self/<name>`，来源不明放 `skills/other/<name>`；
- **modified stray（修改过的游离技能）**——内容与 consolidated copy 不一致的 tracked 技能——输出 diff 摘要，并提示先把偏差记为 `patches/<source>/` 下的逐补丁记录再回收（record-first，ADR-0002）；consolidation 永不自动复制 modified stray。

对 pi 说 "consolidate stray skills"（`my-skills-maintenance`，stray-recovery 分支），或直接跑脚本：

```bash
node scripts/consolidate-strays.mjs             # dry-run 报告（默认，只读）
node scripts/consolidate-strays.mjs --apply <name> [--to self]  # 把某个 new stray 复制进仓库
```

默认 dry-run 不写任何文件；apply 保留 store 副本不动；回收的内容要真正生效，还需 commit + push + 再分发一次。

## 整合新技能

要把一个新技能整合进仓库——全新的上游源、自建技能或散落的技能文件——显式加载 `my-skills-maintenance` 并说明技能与它的来源。加载技能文件本身只会引入它的使用说明，不会启动整合流程；维护技能的 onboarding 分支是唯一入口（`skills/self/my-skills-maintenance/references/onboarding.md`）。

每日 vendor freshness check（`.github/workflows/vendor-freshness-check.yml`，UTC 01:00 定时 + 手动触发）跑 dry-run，把结果变成指派给维护者的单个 `pending-update` issue——上游有未同步内容时开启，副本重新 current 后自动关闭；它从不改文件，真正 sync 仍为手动。

处理 pending update（sync → 对 patched 文件做三方合并 → 更新 pin → 记录补丁 → 验证 → commit/push/close）由 `my-skills-maintenance` 的 vendor-sync 分支承担（统一维护技能）：驱动全程，最终 commit、push 与关 issue 会先征求你的确认。

## 约定

- 每个技能一个目录，内含 `SKILL.md`（目录 + SKILL.md，兼容所有支持该规范的 harness）
- 脚本使用相对 skill 目录的路径，不写死 `~/.pi` 等具体 harness 路径；分发技能正文不得出现机器专属路径（由 `scripts/skill-hygiene.test.mjs` 强制）
- pi 专属技能放 `skills/self/`，必须保留 `disable-model-invocation: true`
- 技能目录（含 `SKILL.md` 的目录）深度不得超过 `skills/<cat>/<cat>/<name>/`（CLI 发现规则上限）；目录内的辅助文件不受此限

## 相关文档

- 日常维护运行手册（如何验证 / 各场景怎么做）：[docs/agents/maintenance_zh-CN.md](docs/agents/maintenance_zh-CN.md)（英文版 [docs/agents/maintenance.md](docs/agents/maintenance.md)）
- 维护规范与迁移计划：[docs/specs/powershell-portability-and-maintenance.md](docs/specs/powershell-portability-and-maintenance.md)
- 仓库协作约定：[AGENTS.md](AGENTS.md)、[docs/agents/](docs/agents/)