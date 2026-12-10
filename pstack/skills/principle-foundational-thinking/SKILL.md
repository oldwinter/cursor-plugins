---
name: principle-foundational-thinking
description: "Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature work, asking what concurrent actors share. Get the data structures right so downstream code becomes obvious."
disable-model-invocation: true
---

# Foundational Thinking（地基式思考）

写逻辑之前先把数据形态搞对。尽早定义核心类型，追踪每一种访问模式，选择匹配主干路径的结构。DRY 的是结构，不是每一行。

在 actor 之间共享状态之前，先问另一个 actor 并发修改它会怎样。答案不是“没影响”，就隔离。

scaffold 优先。对每个后续阶段都有帮助的东西（CI、测试、共享类型）最先做，排在删掉死代码之后。commit 保持小且单一目的。
