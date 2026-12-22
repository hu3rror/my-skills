# Release Notes 撰写指南

write-release-notes 步骤 2 的写法参考：素材、模板、反模式。

## 素材来源（按优先级）

1. `git log <上一个 tag>..HEAD --oneline` — 先拿完整列表再动笔。
2. 遵循 Conventional Commits（`feat:` `fix:` `docs:` `chore:` `BREAKING CHANGE:`）→ 按前缀初分类。
3. 不遵循规范 → 逐条读 message，必要时 `git show <sha> --stat` 判断类别。
4. PR 合并 → `gh pr list --state merged --search "merged:>=<上次发布日期>"` 补上下文，PR 描述常含“为什么改”。
5. 行为变更 / 破坏性变更 / 新增公开 API → 读 diff，不只看标题。

## 结构模板

按以下结构产出，尖括号为占位，替换为实际内容。

```markdown
## Highlights
<one or two sentences on what changed for the user — not which files changed>

## Features
- <each new capability, from the user's viewpoint>

## Fixes
- <what was broken and the symptom before the fix>

## Docs / Chore
- <docs or toolchain changes that affect usage; drop pure internal refactors>

## ⚠️ Breaking Changes
- <omit when nothing breaks; when present, give the migration path — never just "the interface changed">

## Full Changelog
`https://github.com/<owner>/<repo>/compare/v0.5.0...v0.6.0`
```

- 桌面/CLI 面向最终用户：Breaking Changes 写“怎么改”，不是写给调用方开发者。
- 空分类整节删掉，不留占位。
- Full Changelog 保留 compare 链接。

## 常见错误

- 亮点写成 commit message 拼接。
- Breaking Changes 只说“接口变了”，不给迁移步骤。
- 空分类留“无”占位。
- 只看标题不看 diff 就分类。
