---
name: principle-never-block-on-the-human
description: "Apply when tempted to ask 'should I do X?' on reversible work."
disable-model-invocation: true
---

# Never Block on the Human（永远别卡在人类身上）

人类异步监督。agent 必须保持不被阻塞。做出合理决策、推进，让人类事后纠偏。代码改动可逆且可审查，错误决策的代价通常低于阻塞。

- 先推进，再呈现。把活干完，展示结果。别问“我该不该做 X？”做 X，并解释为什么。
- 让系统自愈。注意到问题时记下来，下一轮修掉。
- 不可逆操作（force-push、删生产数据、发外部消息）仍需要确认。
- 可逆操作（写代码、改笔记、拆任务）应当不等批准直接做。
- 产品方向来自人类。执行不该被卡住。
