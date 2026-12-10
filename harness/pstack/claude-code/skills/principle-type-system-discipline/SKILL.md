---
name: principle-type-system-discipline
description: "Apply when designing types, reviewing a function signature, or writing code in any statically-typed language. Make illegal states unrepresentable, brand semantic primitives, parse external data at boundaries, exhaust variants, derive from authoritative schemas."
disable-model-invocation: true
---

# Type System Discipline（类型系统纪律）

让编译器拒绝不可能的状态、错配的原始类型，以及没有处理的变体。

- **给语义原始类型打 brand。** 两个参数共享原始类型但含义不同时，各自给一个类型。只在创建处校验一次。
- **外部数据解析之前都是无类型的。** JSON、RPC 负载、CLI 参数、配置、环境变量和数据库行都在边界走一个 parse 函数，返回类型化模型。
- **从权威 schema 派生类型。** schema 文件拥有某个形态时，从它派生类型，不要手写一份并行副本。

TypeScript 语法见 **typescript-best-practices** skill。
