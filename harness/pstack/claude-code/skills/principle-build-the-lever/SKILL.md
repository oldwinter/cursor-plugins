---
name: principle-build-the-lever
description: "Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks. Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand. The tool is the artifact a reviewer can rerun."
disable-model-invocation: true
---

# Build the Lever（造杠杆）

工作不平凡时，构建那个能做这件事的工具（codemod、脚本、生成器，或可重跑的检查），而不是手工硬做。门槛是平凡与否，不是重复与否。只有几处一眼看清的编辑才跳过工具。

- 第一个单元先手工做，然后造工具，并在这个单元上重跑来证明它。让它能安全重跑。
- 确定性工具胜过 fan-out。真要 fan out 时，把配方、验证契约和围栏写成一份委托要读、且不能改的 skill。
- 应用这条原则会产出一个文件。diff 里没有脚本、codemod、生成器或委托 skill，就是没应用。工作活得比会话久时，把它 commit 进去。
- 构建能干活或证明的最小脚本，永远不是框架。
