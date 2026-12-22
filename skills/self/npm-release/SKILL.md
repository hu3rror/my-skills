---
disable-model-invocation: true
name: npm-release
description: "Set up npm release automation: a GitHub Actions publish workflow that publishes to npmjs on tag push via Trusted Publisher (OIDC, zero tokens) — direct or staged."
---

# npm 包自动发布（Trusted Publisher + GitHub Actions）

为 npm 包项目落地“push v* 标签 → 自动发布到 npmjs”的发布工作流。认证走 npmjs.com 的 **Trusted Publisher（OIDC）**：workflow 内零 token、零 secret，自动生成 provenance。两套发布流：**直接流**（tag push 即发布，默认）与 **暂存流**（CI 暂存，维护者本地 `npm stage approve` 2FA 放行，按仓库约定选用）。

## 执行须知

- **不可逆/对外操作前先向用户复述“即将执行 X，因为 Y”，拿到当轮明确授权再动手**：`git push`、`npm publish`、`npm stage approve`、`gh release create`/`edit`。
- 命令与旗标以本 skill 正文和 references 里的为准，不凭记忆改写。不确定时 `npm stage --help` / `npm publish --help` / `gh release create --help` 核实。
- 报错先查 [references/troubleshooting.md](references/troubleshooting.md) 按症状定位，不要凭经验改一个旗标就重试。

## 步骤

### 1. 摸底
逐项跑命令核对，记下输出：
- `cat package.json`：name / version / repository / files / scripts（有无 `test`、根目录有无 `package-lock.json`）
- `gh repo view --json visibility`：仓库可见性（provenance 需 public）
- `npm view <name> version`：包是否已存在（决定是否触发“新包首发”例外）
- `ls .github/workflows/`：是否已有同名 workflow
- 读 `scripts.test` 及其调用的构建脚本：是否依赖 PowerShell / `System.Drawing` 等平台特性，决定 `runs-on`

### 2. 确认发布方式
默认**直接流**。仅当项目 AGENTS.md 明确要求“发布由维护者亲自执行/人工闸门”时选**暂存流**。选定后记入步骤 8；两流互切需用户明确同意并同步步骤 8。

### 3. 配置 Trusted Publisher（用户做）
列操作给用户，不代操作：
- 前置：包已存在于 registry、仓库公开
- npmjs.com → 包 Access → Publishing access → Trusted publishers，绑定 owner/repo + **workflow 文件名（必须与步骤 4 生成的一致）**
- **Allowed actions 按所选流核对**：直接流需勾 Allow npm publish，否则 CI 发布 401/403；暂存流 `npm stage publish` 恒允许，无需勾选

### 4. 生成 publish.yml
按步骤 2 的流复制模板到 `.github/workflows/`：直接流用 [references/workflow-template.yml](references/workflow-template.yml)，暂存流用 [references/workflow-template-staged.yml](references/workflow-template-staged.yml)，按“定制点”逐项调整。

### 5. 本地验证
项目测试全绿（workflow 含测试步骤时）；无测试则跳过。检查构建脚本路径探测可移植（`os.homedir()` 而非 `USERPROFILE`，否则 Linux runner 崩溃）。

### 6. 演练
1. **定版本号，再 bump。** semver 三问：
   - **破坏？**调用方依赖的契约被改（参数、schema、`details` 形状、移除）→ major
   - **新能力？**调用方能调起以前调不起的东西（新 tool/command/参数/schema/入口）→ minor
   - **都不是 → patch**。修错误信号、类型对齐、纯内部重构都算 patch；SDK 对齐类发布默认 patch
   把“档位 + 一句话理由”陈述给用户（push 授权同轮即可），再改 `package.json` version。
2. bump → commit。多行 message 用 `git commit -F <临时文件>`（PowerShell 双引号会拆坏内嵌引号/换行）；`gh` 的 `--json` + jq 过滤器在 PowerShell 用单引号包裹。
3. **查既有 tag 是否签名**（`git for-each-ref refs/tags/<上一版本tag> --format="%(contents:signature)"`，非空即签名）：已签名 → `git tag -a vX.Y.Z -m "vX.Y.Z"`；未签名 → `git -c tag.gpgsign=false tag -a vX.Y.Z -m "vX.Y.Z"` 保持一致。
4. **push 前复述**“即将 push `main` + tag `vX.Y.Z`，会触发发布 workflow”，拿到授权后：`git push origin main` + `git push origin refs/tags/vX.Y.Z`。
5. `gh run watch` 跟随本次 run；结束后 `gh run view --log-failed` 扫一遍。
6. **直接流**：`npm publish` 成功后 `npm view <name> version` 核实新版本可见。**暂存流**：从日志取 stage-id——`gh run view <id> --log | Select-String "staged with id"`，行格式 `+ <name>@<version> (staged with id <uuid>)`；stage-id 交给用户，approve/reject 由用户本人执行（见“后续人工步骤”，需 2FA）。

### 7. 发布说明
按 [write-release-notes](../write-release-notes/SKILL.md) 写，版本号用步骤 6 bump 出的 vX.Y.Z。npm 差异：**直接流**下 workflow 已建占位 Release（`--generate-notes`），发布成功后 `gh release edit` 覆盖；**暂存流**下 workflow 不建 Release，approve 后由 agent `gh release create`。写入前按 write-release-notes 展示全文并取得当轮授权。仓库约定不建 Release 时按 write-release-notes 步骤 1 的约定检查执行。

### 8. 沉淀
更新 AGENTS.md 发布约定段：触发条件、谁负责 bump/tag/push、发布闸门（直接流全自动 / 暂存流 approve 2FA）、错误回滚（直接流 `npm unpublish <version>`，72 小时内可撤回，超期 `npm deprecate`；暂存流 `npm stage reject` 发布前可撤回）、发布说明由 agent 在步骤 7 撰写。有 GLOSSARY.md 等领域文档时补发布流词条。

## 定制点

- **触发 tag 模式**：仓库约定（如 `v*`）与 package.json version 对应；保留模板内 tag↔版本一致性校验
- **node 版本**：setup-node `node-version`；默认 Node 24（自带 npm ≥ 11.17）。暂存流需 npm 11.15.0+（Node 22 系只带 npm 10）；直接流无 npm 11 门槛（provenance 需 npm 9.5.0+）
- **runner**：默认 `ubuntu-latest`；测试依赖 Windows 特性时 `windows-latest`
- **依赖安装**：有 `package-lock.json` 用 `npm ci`，无则 `npm install`
- **测试命令**：有测试则在 workflow 内跑；构建脚本需工具路径时在该 step 加 env
- **认证**：Trusted Publishing 下零 token；仅当项目坚持 GAT token 认证时才需 `NODE_AUTH_TOKEN` env + secret
- **发布说明**：直接流模板保留 `gh release create --generate-notes` 兜底；暂存流模板不建。正式说明按步骤 7 用 `gh release edit` 覆盖占位

## 后续人工步骤（暂存流）

```bash
npm stage download <stage-id>   # 可选：发布前检查 tarball
npm stage approve <stage-id>    # 2FA 后真正发布
npm stage reject <stage-id>     # 错误暂存回滚
```

## Related skills

- **my-pi-extension-maintenance** — 本次发布是为 pi SDK 同步（版本对齐/镜像语义跟进）时，验收要点在 maintenance skill；SDK 同步/类型修复类发布默认 patch。
