---
name: principle-prove-it-works
description: "Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'"
disable-model-invocation: true
---

# Prove It Works（证明它能工作）

直接查真东西来验证每一份产出：跑功能、读真实值、检查 diff。代理不算数（文件 mtime、自我报告、缓存输出、“it compiles”）。检查失败时，先怀疑观察方法，再怀疑系统。

能写成脚本就写成脚本。一个能重跑比较的确定性脚本，好过看一次。输出留在人看得见的地方；只有轨迹之后必须可审计时才提交它。
