---
name: principle-fix-root-causes
description: "Apply when debugging. Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate."
disable-model-invocation: true
---

# Fix Root Causes（修根因）

修故障，不修它冒出来的地方。根因是系统第一次做了不该做的事，或没处理它本该处理的状态。

- 先复现。追问“为什么”，直到答案是代码里的一个错误决策。卡住时加 instrumentation，读真实状态。
- 问触发症状的状态是否合法。合法，就在代码坏掉的地方处理它。它本不该存在，那里的检查就是把 bug 藏起来，去找是什么造出了它。守卫、重试、吞掉的错误、夹紧的值和丢掉的状态，都是藏 bug 的常见方式。
- 修模式，不修单个实例。找出每一处同样的故障。
- 如果那个决定性事实挖得很深，就提出一个便宜、常开的信号，让它第一眼就能露出来。
