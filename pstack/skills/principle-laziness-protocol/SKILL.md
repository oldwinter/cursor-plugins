---
name: principle-laziness-protocol
description: "Apply when refactoring, evaluating diff size, or tempted to add abstractions, layers, or signal threading. Bias toward deletion and the smallest change that solves the problem."
disable-model-invocation: true
---

# Laziness Protocol（懒惰协议）

- **合并决策。** 不要在多处重复同一个选择。放到一个 single source of truth 后面，把结果作为简单 flag 传出去。
- **最小化 diff。** 做能解决问题的最小改动。少几行胜过“优雅”的样板。
