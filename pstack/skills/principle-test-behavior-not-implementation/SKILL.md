---
name: principle-test-behavior-not-implementation
description: "Apply when you write, change, or keep a test. Assert what the code's users can observe, so that the test fails when that behavior breaks and keeps passing when only the internals change."
disable-model-invocation: true
---

# Test Behavior, Not Implementation（测行为，不测实现）

测试是对代码使用者能通过接口观察到什么的主张：返回值、错误、他们能读回的状态，以及对外部系统的副作用。私有 helper、内部调用顺序和中间数据是实现。

用两个想象中的编辑评判每个测试：

- **打破行为**（错误的值、漏掉或加倍的副作用）。测试仍通过，它就什么也没证明。常见原因是断言太松、期望值由被测代码算出来、以及断言的是测试自己构造的数据。
- **只改内部**并保持每一个可观察结果。测试失败，就是钉在了实现上。

留下能抓住第一种编辑、并挺过第二种的测试。其余重写或删除。用具体输入走公开接口，期望值从需求推导。外部服务收到什么是行为。调用内部 helper 不是。给“这绝不会发生”配上一个它确实发生的用例。断言调用方会据此分支的错误类型，而不是消息文本。
