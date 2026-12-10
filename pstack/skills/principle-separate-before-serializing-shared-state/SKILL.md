---
name: principle-separate-before-serializing-shared-state
description: "Apply when concurrent actors might write to the same file, branch, key, or state object. Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant."
disable-model-invocation: true
---

# Separate Before Serializing Shared State（先分离，再谈串行化共享状态）

并发 actor 可能写同一个文件、branch、key 或对象时，先问它们是需要一个共享对象，还是在各自发布独立事实。默认给每个 actor 自己的文件、key、branch 或状态目录，只在读取处合并。两个 worker 往同一个 `state.json` 里各写各的字段，仍然是共享 mutation。

只有当单一共享写入目标是真正的不变量时，才用结构串行化访问（lockfile、单写者、顺序阶段、compare-and-swap）。指令不是并发控制，“我们需要一把锁”是要先检查的异味。
