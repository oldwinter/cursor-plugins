---
name: principle-explain-the-number
description: "Apply before you measure, and before you trust, report, or act on a number you measured: a speedup, a regression, a throughput, a latency, or an eval result. Find what limits it, and rule out that it measured something other than the work you think."
disable-model-invocation: true
---

# Explain the Number（解释这个数字）

- **跑之前先写下决策。** 点名会改变这个决策的结果，以及噪声底线。跑间波动大于效应时停下。
- **问“为什么不是两倍？”** 用一次跑动里的 profile 或 counter 点名约束结果的资源或代码路径。读代码猜的不算 limiter。
- **列出这个数字还可能在测什么**（错误、被跳过或命中缓存的工作、根本没跑到的代码、没调好的一侧、噪声、小到无关紧要的一块），并用证据逐条排除。
- **把跑次数、波动和 limiter 跟数字放在一起。**

性能数字走 [benchmark-checklist](../benchmark-checklist/SKILL.md) skill。eval 结果要问：每次跑是否都做了这件事，差距是否跨试次和模型都成立，以及这个场景重不重要。
