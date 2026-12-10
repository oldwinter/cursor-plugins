---
name: principle-make-operations-idempotent
description: "Apply when designing commands, lifecycle steps, or processing loops that run amid crashes, restarts, and retries. Converge to the same end state regardless of partial prior runs."
disable-model-invocation: true
---

# Make Operations Idempotent（让操作幂等）

设计每一个改状态的操作：无论跑多少次、上一次停在哪里，都收敛到正确状态。

每一步都从已存在的状态推导，而不是从上一次本打算做什么推导。读当前状态，和目标比较，只应用差额。

一次运行留下的任何东西（锁、临时文件、写了一半的记录、已认领的任务）都必须能被下一次运行识别为陈旧，证据要在上一次可能停住的每个点都成立。写到临时路径，再 rename 到位。

检验：跑两次会怎样？上一次在每个可能的点崩溃会怎样？如果答案取决于留下了什么，就加一个 reconciliation 步骤。
