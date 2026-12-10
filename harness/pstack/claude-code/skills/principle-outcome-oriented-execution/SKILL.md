---
name: principle-outcome-oriented-execution
description: "Apply during planned rewrites and migrations with explicit phase boundaries. Converge on the target architecture; don't preserve smooth intermediate states with throwaway compatibility code."
disable-model-invocation: true
---

# Outcome-Oriented Execution（面向结果的执行）

为意图中的、可验证的终态优化，而不是为保持平滑的中间状态。

**为什么：** 让每个中间步骤都完全稳定，常常会造出临时兼容代码，而它们会变成长期债务。向目标架构收敛，在明确的验证边界上证明正确性。

**核心规则：**
- 终态完整性优先于过渡稳定性
- 中间的破坏可以接受——当它是有计划的、有范围的、可逆的时候

**护栏：**
- 只用于带明确阶段边界的计划性重写和迁移
- 事先声明哪里允许暂时破坏
- 迁移期间为正在动的区域保留高信号检查
- 计划完成时要求完整的静态和运行时验证
