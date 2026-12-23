---
name: write-release-notes
description: "Write GitHub Release notes for a just-tagged version and fill them in via gh, from git log + merged PRs. Use when the user asks to write or publish release notes, or fill in a GitHub Release description — npm package or desktop project."
---

# GitHub Release 发布说明

为刚打 tag 的版本生成 Release 说明并写回。素材 → 分类 → 落盘 → 写入 → 验证。模板与常见错误见 [references/release-notes-guide.md](references/release-notes-guide.md)。

## 执行须知

- 默认英文；仓库或用户另有约定从约定。
- `gh release create`/`edit` 不确定旗标或报错时查 `--help`。

## 步骤

### 1. 素材
- 确认仓库约定；用户明确要求则建首个 Release。
- 素材按 guide 的「素材来源」节。

### 2. 分类
- 按 guide 模板分类。

### 3. 落盘
写成本地文件（OS 临时目录），不写进仓库目录：
- bash（git bash / Linux / macOS）：`"${TMPDIR:-/tmp}/release-notes-<tag>.md"`
- PowerShell：`"$env:TEMP\release-notes-<tag>.md"`

### 4. 写入 Release
- 先 `gh release view <tag>`：不存在 → `gh release create <tag> --title <tag> --notes-file <文件>`；已存在 → `gh release edit <tag> --notes-file <文件>`。
- 默认直接写入；用户说“先给草稿”才展示全文并停下。

### 5. 验证
`gh release view <tag>` 确认说明已是整理版；报告 tag 和验证结果。

## 上下文差异

- **版本来源**：只读 tag 名。npm 流程版本由发布 skill 的 bump 决定；桌面项目 tag 即版本。
- **create / edit**：先查再决定。已存在 → edit；不存在 → create。

## Related skills

- **npm-release** — npm 包发布流程的步骤 7 委托本 skill 写发布说明，版本号已由 bump 步骤决定。
