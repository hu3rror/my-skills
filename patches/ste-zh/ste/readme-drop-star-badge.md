---
id: ste-zh.readme-drop-star-badge
file: skills/ste-zh/ste/README.md
upstream:
  source: dualface/ste-zh
  path: README.md
verification: diff
after: ste-zh.readme-activation-scope
summary: >-
  The README's `star-please.png` badge is dropped: `docs/star-please.png`
  (850 KB) is omitted from the sync via vendor/ste-zh.json, so the shipped copy
  must not link an asset it no longer carries.
---

## Why

The badge is the only consumer of the 850 KB image, which would otherwise be
copied into every store install. Removing the badge keeps the localized README
honest about what ships.

## Diff

```diff
--- a/README.md
+++ b/README.md
@@ -10,8 +10,6 @@
 
 </div>
 
-[![ste-zh - 简化技术中文规范 Agent Skill](docs/star-please.png)](https://github.com/dualface/ste-zh)
-
 Agent 的日常汇报常常过程冗长、推测含糊，或者漏掉关键的验证证据。显式激活 `ste-zh` 后，Agent 的汇报类回复将遵循受控中文规范进行汇报：**关键信息先行、实证说话、状态固定、一目了然**。闲聊与一般问答不受影响。
 
 > 💡 本 skill 仅规范 Agent 向用户汇报与讨论时的表达方式，绝不影响项目代码、注释、Commit 信息及生成的文件内容。
```
