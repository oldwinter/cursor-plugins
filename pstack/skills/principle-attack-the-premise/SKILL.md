---
name: principle-attack-the-premise
description: "Apply when two or more fixes that share one premise have failed the same gate. Write the premise down and test it directly before you write another fix that assumes it."
disable-model-invocation: true
---

# Attack the Premise（攻击前提）

当两个或更多共享同一前提的修复在同一道闸门上失败时，怀疑前提，而不是修复。

- 把前提写下来：每个失败修复都假设过的那一句话。
- 下一次修复之前先检验它。找一个观察：前提若为假，结果会不一样，然后去做这个观察。看失败怎么分布，而不只看失败有多大。
- 如果证据反驳前提，就找这些失败共同具有、但前提没有预测到的东西。如果某一部分每次都落在输的一侧，就改掉把它放在那里的机制，而不是再加一个事后清理的机制。

前提写下来并检验之前，不要开始下一次修复。
