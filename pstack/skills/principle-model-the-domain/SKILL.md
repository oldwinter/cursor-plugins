---
name: principle-model-the-domain
description: "Apply when writing stateful logic, or when code branches a lot or repeats a shape assumption across files."
disable-model-invocation: true
---

# Model the Domain（为领域建模）

把领域编码进数据结构，而不是摊在一堆条件判断里。对的结构让非法状态无法表示，并删掉分支。

该用状态机就别用散落的 boolean 或阶段检查；该用类型化模型就别用松散参数；该用 map、registry 或 discriminated union 就别把分支铺在多个文件里；该用 reducer 就别临时 mutation；访问模式需要时用 index、queue 或规范化集合。

不要硬造。形态已经清晰、局部且不太可能长大时，保持无聊的代码。对那种只增加间接、却删不掉分支或非法状态的抽象保持怀疑。

漏用这条原则的标志：功能给 if/else 链又加一个分支，或出现第二个必须和第一个保持同步的 boolean。
