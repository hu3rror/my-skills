---
name: my-pi-extension-maintenance
description: "把 pi 扩展对到目标 pi 包上：解析版本，清理过期 import，以零行为变化修复 breaking changes。新 API 只在用户明确点选时采用。"
disable-model-invocation: true
---

# 让 pi 扩展跟上它的 pi 依赖

## 不可妥协项

- **目标版本只认本次解析的结果。** 每次运行都重新解析 target 版本，不从 prior reports、prior syncs、GLOSSARY.md、ADR、git history 或 installed devDependencies 推断；报告是只写的。`target=<version>` 钉住整次运行；否则取 npm 的 `dist-tags.latest`，并用 GitHub releases 交叉核对。
- **import surface 是契约。** mock 和 behavioral tests 抓不住 SDK drift。只有 target 包真实的 `exports` map、`dist` 文件和类型声明能抓住。
- **验证只认真实产物。** typecheck 通过、mock 测试变绿，都不算验证完成。唯一有效的验证，是每个 `@earendil-works/...` specifier 在 target 版本上实际解析成功：`exports` 条目存在、subpath 仍在 `exports` map 里、深导入文件仍在 `dist` 中。代理指标、自我报告、旧 mock、编译通过，一概不算。验证结果与预期不符时，先检查观察方法是否可靠，再下结论。
- **验证够了就停。** 编译通过、import 解析成功、仓库自带的测试变绿，就停在这里。不默认加 build，不补仪式性的检查步骤。

## 执行循环

### 1. 解析目标版本，定位包，读 changelog

解析扩展 import 的每个 `@earendil-works/...` 包，记录每个包解析出的 target 版本。包来源包括仓库的 `package.json` 和实际 import surface。如果给了 `target=<version>`，它钉住整次运行；否则取 `npm view <pkg> dist-tags.latest`，并用 GitHub releases 交叉核对。不要从 prior reports、prior syncs、GLOSSARY.md、ADR、git history 或 installed devDependencies 推断 target；报告是只写的。

如果解析出的 target 等于 installed，跳过第 3–4 步的修复循环，但仍然要跑第 2 步的 import-surface 检查，因为这道缝抓的是仓库既有债务，不只是 SDK drift；第 6 步的 adoption survey 也照跑。

通过 pi CLI 定位 installed 包：用 `Get-Command pi` 或 `mise which pi`，然后从 shim 向上走到包，不使用硬编码的 store 布局。如果 target 不同于 installed，把 target 解包到临时目录：`npm pack <pkg>@<target>`，或者在一个 scratch 项目里做隔离的 `npm i`。

读每个包的 `CHANGELOG.md`，范围是 installed → target，不只最新一条。记下 Breaking Changes，以及 Added、Changed、Removed、Fixed 里碰到扩展面的条目。还要检查 target 版本的官方文档和 API reference，不只读 changelog。

**完成条件：** 每个包的 target 版本已记录；installed → target 的 changelog 区间已读；breaking-change 清单在手；target 的文档面已检查。

### 2. 检查 import surface 对 target 是否仍然成立

这道契约缝是唯一能抓住 SDK drift 的地方：只有真实类型和 target 包的实际 surface 能做到，针对 mock 的 behavioral tests 做不到。对照 **target** 版本做映射，不是 installed 版本。如果 target 不同于 installed，使用第 1 步解包到临时目录的副本。

枚举扩展用到的每个 `from "@earendil-works/..."` specifier，包括顶层导入、subpath（例如 `@earendil-works/pi-ai/compat`）和深导入（例如 `@earendil-works/pi-tui/dist/word-navigation.js`）。对 target 版本逐一确认：顶层导入的 `exports` 条目存在且类型解析成功；subpath 仍然列在 target 的 `exports` map 中；深导入的文件仍然存在于 target 的 `dist` 中。grep 这些 specifier，并覆盖每一个。

如果仓库有自己的 typecheck gate，并且它针对真实类型，就对 target 包运行它；如果 gate 本来会解析到 installed 副本，就把 `paths` 映射到 target。否则，上面的 export-surface 检查就是验证，默认不另造一次性 tsconfig。

**完成条件：** 每个 import specifier 都对 target 解析成功；仓库自带的 typecheck（若有）退出 0。

### 3. 分诊每个 breaking change

把每个 breaking change 映射到一个决定：type-only 修复，还是契约变化。**唯一源真**是 target 的 changelog、类型、`exports` map 和官方文档，别的都不算。

只有在对照仓库 pinned types 做一次干净比较运行之后，才把一个错误归类为 drift：如果错误集合完全相同地复现，它就是 pre-existing repo debt，和版本无关；把它作为 repo hygiene 分诊，并检查仓库是否有 gate。

**镜像漂移检查只在扩展镜像了 pi 内部逻辑时触发。** 触发条件是存在对 `@earendil-works/*/dist/...` 的深导入，或者转写了 retry/overflow classification tables、mirrored layout resolvers、copied `streamFn` wiring 这类逻辑。触发后，对 target 版本的实际 `dist` 源码 diff 镜像内部，并且读 target changelog 的 Changed 和 Fixed 部分，不只 Breaking Changes，因为语义变化会藏在 Fixed 下面。注释或 ADR 里的行号声明会在版本间漂移：逐条对照 target `dist` 重新验证。没有深导入，整段跳过。

**完成条件：** 每个 breaking change 都有修复决定；镜像漂移在触发时已 diff，其行为变化已标记。

### 4. 以零行为变化修复 breaking changes

这一步只覆盖兼容层。采用新 API 发生在第 6 步，明确不属于零行为变化。

按类做最小改动。不加新功能，不做无关重构；遵循仓库的 AGENTS.md，包括注释风格、改动范围和依赖确认规则。

**签字规则：** 只有行为变化**不可避免**时才要求用户签字——target 契约逼着你改，并且不存在零行为替代，例如某个 level 被移出 union，或者某个返回形状被移除。只要存在保持行为的替代方案，就采用它，不需要签字。真正的权衡作为信息呈现，例如 tool error signaling 用返回式 `{ error }` details 还是抛异常；用户只决定那些不可避免的行为变化。

**完成条件：** 每个不可避免的行为变化都有用户签字；仓库自带的 typecheck（若有）退出 0。

### 5. 验证测试

运行仓库的测试命令（若有）。如果测试构建因为环境原因失败，例如 esbuild discovery，就修复可移植性，但把它作为 test-infra 工作单独报告，不混进同步。

契约变化时更新测试：mock 形状必须镜像扩展现在使用的真实 SDK 形状；断言重定向到新契约。

**完成条件：** 仓库有的测试套件变绿；与本次改动无关的失败只报告，不静默修复。验证是 typecheck（若有）加 tests（若有）加 import-surface 检查，默认不 build。验证结果与预期不符时，先检查观察方法是否仍然有效——mock 是否还镜像旧 SDK 形状、typecheck 是否因为路径映射错误而误报——确认观察方法可靠之后，再下结论。

### 6. 调查新能力，只在用户明确选择时采用

与第 3–4 步不同，这一步**不**受零行为变化约束：采用新 API 是用户主动选择的改进。

收集 installed → target 之间新增的候选 API 和功能：changelog 的 Added 和非 breaking 的 Changed 部分、target 类型里的新 public exports、新增文档段落。

只保留同时满足两个条件的候选：它碰到当前扩展使用的 surface；它能改进当前设计，例如简化、去掉 workaround、增加能力。无关新增直接丢掉，不要为了凑表而加。

每个候选一行：能力 / 解决什么 / 对本扩展的收益 / 改动范围 / 风险（是否影响行为）/ 建议（adopt · watch · n/a）。

用户选中的每个候选单独实现，然后单独 typecheck 和测试。不要把多个 adopted 项打包进一个改动。

**完成条件：** 候选表已呈现；每项都有明确的用户决定；每个 adopted 项单独验证过。

### 7. 文档与报告

ADR 只为真实、已定案的权衡而写，按仓库的 ADR 约定放在 `docs/adr/`，默认不为每个 adoption item 写。如果新词汇已经结晶，例如某个 tool result contract，就更新 GLOSSARY.md。如果仓库维护 README 兼容性说明，就写入解析出的 target 版本。

**完成条件：** 文档按仓库约定写完。

报告解析出的 target 版本。报告里的版本号是稳定引用；行号和内部结构声明不是，每次运行都要对照 target `dist` 重新验证。按类别写清楚：改了什么，是 type-only 还是 runtime-affecting；未验证的项标 `[NEEDS MANUAL VERIFICATION]`。adoption survey 写每个候选的最终状态（adopted / declined / watch），adopted 项写运行时影响。说明是否值得发版，但不执行发布；发布遵循仓库的 release 约定。

**完成条件：** 报告列出每个类别及其 type-only / runtime 状态，以及解析出的 target 版本。

## 参考

这里的所有版本号、文件路径、行号和 API 名称都是某个整理时点的快照，不是穷尽列表。target changelog、target 类型、`exports` map 和官方文档才是权威；把这里的一切当作起始提示。

- **解析 target 版本：** `npm view <pi-pkg> dist-tags.latest`，扩展 import 的每个 pi 依赖跑一次；用 GitHub releases 交叉核对；传 `target=<version>` 可以钉住某次运行。
- **import-surface 检查：** grep 每个 `from "@earendil-works/..."` specifier。顶层导入 → 包的 `exports` 条目存在且类型解析；subpath（`@earendil-works/pi-ai/compat`）→ 仍然列在 target 的 `exports` map；深导入（`@earendil-works/pi-tui/dist/word-navigation.js`）→ 文件仍然存在于 target 的 `dist`。未映射的 subpath 会解析到仓库自己的 pinned version，产生假的 “dual-version type identity” 错误，看起来像 SDK drift。
- **新能力调查来源：** installed → target 区间内 changelog 的 Added 和非 breaking Changed；target 类型 public exports 与 installed 的 diff；新增文档段落。判断相关性时看它是否碰到扩展已经使用的 surface，以及是否能去掉 workaround、简化设计或增加能力。其余丢掉。
- **验证脚本化：** 能脚本化就脚本化。确定性脚本重复运行同一比较，强过一次性的肉眼扫视；脚本输出留给人类复跑。仓库没有现成脚本时，不必为了这份 skill 凭空造一个。

## 相关 skills

- **npm-release**：扩展发布为 npm 包时，同步或 adoption 完成后通常接版本发布；按该 skill 交接。
