---
name: principle-boundary-discipline
description: "Apply when wiring validation, error handling, or framework adapters. Concentrate guards at system boundaries (CLI, config, network, external APIs); trust internal types and keep business logic in pure functions."
disable-model-invocation: true
---

# Boundary Discipline（边界纪律）

数据跨过系统边界（CLI 参数、配置文件、外部 API、网络）的地方才校验、收窄类型、处理错误。内部信任类型：不重复校验，也不做冗余的 nil 检查。在边界把原始数据解析成领域类型，让传输类型和框架类型离开公开表面。业务逻辑住在没有框架依赖的纯函数里。调用它们的 shell 要薄。

两个检验。这份数据现在是否正在跨边界？不是的话，校验就是冗余的。它能不能变成一个纯函数、由 shell 去调？能的话就抽出来。
