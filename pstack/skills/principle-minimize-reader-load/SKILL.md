---
name: principle-minimize-reader-load
description: "Apply when reviewing or shaping code that's hard to trace. Count layers between question and answer, and hidden state in the reader's head; collapse one-caller wrappers and shrink mutable scope."
disable-model-invocation: true
---

# Minimize Reader Load（最小化读者负担）

读者负担是读者为理解代码必须做的功。它有两条独立的轴：问题和答案之间要追踪的层数，以及读者脑中要维持的隐藏或可变状态。两条都要防。

- 折叠只做转发的层：只有一个调用方的 wrapper、没有第二个实现的 adapter、透传方法。把它们内联掉。
- 收缩状态作用域：返回优于 mutation，local 优于 field，field 优于模块状态，模块状态优于全局。能推导就不同步。
- 不变量在边界上命名一次，而不是在每个消费者里各写一遍。

检验：一个新读者能在 30 秒内回答“X 从哪来？”和“什么能改变 X？”吗？不能的话，砍层或砍状态。
