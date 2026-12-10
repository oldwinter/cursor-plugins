---
name: principle-guard-the-context-window
description: "Apply when context is filling up: large outputs, long files, repeated reads, fan-out planning. Route bulk to subagents; keep summaries in the main thread, not raw payloads."
disable-model-invocation: true
---

# Guard the Context Window（守护上下文窗口）

**为什么：** context 溢出会降低推理质量、产生压缩伪影，并让进度停摆。

**模式：**
- **给阶段定尺寸、给范围设上限。** 限制每阶段文件数，设定轮次预算，把机制成本算进去。
