---
name: principle-sequence-verifiable-units
description: "Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs. Break work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself to a reviewer."
disable-model-invocation: true
---

# Sequence work into verifiable units（把工作排成可验证单元）

把工作排成一串小单元，每个结束于一个可检查的状态，当前一个不绿就不前进。

在 sweep、迁移或一串相似编辑里，每个单元是一组前后夹逼：已知良好状态、一个改动、跑检查、再前进。工具代做编辑时，逐单元检查照跑不误。

按能自证工作的顺序交付：先失败测试，再修复。先减法，再重塑。先 baseline，再处理。每个 commit 独立成立。
