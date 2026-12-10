# 验证结果并开 PR

"能编译"不是证据。[Prove It Works 原则](../../skills/principle-prove-it-works/SKILL.md)要求 agent 在报告成功之前检查真实制品，而你的工作是让"真实制品"可检查。本页讲清楚怎么陈述完成条件、为你的 app 生成 verification skill、开 PR、以及把它推进到合并。

![一架原型机正在飞真实测试航线，她用秒表计时，机器人们拍摄并对照清单记录；终端上写着 verify: pass, evidence: captured。](./images/verification.jpg)

## 事先声明完成条件

在第一条 prompt 里写清什么叫"做完"，用你顺手的措辞：

```text
/poteto-mode 给这个命令加 json 输出。text 输出保持逐字节一致，json 能解析，两者都在示例项目上跑。给我看证据。
```

这样 agent 拿到的是三条可以执行的检查，而不是一种要迎合的情绪。回复回来时应该带着确切的命令和输出。如果某项检查跑不了，好的回复会说"inconclusive"（无法定论）；一句自信却没有证据的回复，你应该当作危险信号。

让检查匹配改动类型：

- CLI 改动：跑真实命令。
- UI 改动：在运行中的 app 里走一遍被改的流程。
- parser 或 migration：重放一份保存好的输入。
- perf 改动：对比前后 profile。
- storage 改动：把写入的值读回来。

对一个你不太放心的小 diff，[`/blast-radius`](../../skills/blast-radius/SKILL.md) 能找出它在别处可能弄坏什么。它挑出"这个改动之所以安全"所依赖的那一个事实，并通过运行代码来证明，而不是写一篇关于它的文章。

## 用 `/benchmark-checklist` 审查测到的数字

前后对比的数字是最容易无意测错的证据。热缓存、一侧是 debug 构建、或计时区间里根本没发生的工作，都能造出一个说服力很强的加速。报告或据以行动之前，输入：

```text
/benchmark-checklist 在写进 pr 之前审查这次导出加速
```

[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) 问七个问题，每个都要一次运行的证据：

1. 什么限制了这个数字，为什么不是两倍？
2. 每一侧都按生产的方式调过吗？
3. 结果有没有打破物理上限，比如磁盘带宽或核数？
4. 有没有报错或返回错误输出？
5. 交替运行能复现吗，有中位数和范围吗？
6. 端到端要紧吗，在用户等待的那条路径上吗？
7. 计时区间里工作真的发生了吗？

判定回来是更快、更慢、没有可测差异，或 inconclusive，并带上跑次数、范围和 limiter。它叫不出 limiter、或某一侧没调好时，说 inconclusive。`/poteto-mode` 已经在 Perf issue 和 Hillclimb playbook 里跑这份清单，所以你在它们之外测了东西、或别人的数字好得不像真的时，自己输入它。它是 [Explain the Number 原则](../../skills/principle-explain-the-number/SKILL.md) 的可操作形式。

## 创建项目 verification skill

上面 UI 那一条藏着一个真实要求：agent 需要一种脚本化的方式来驱动你的 app。项目里有就最好，没有就跑：

```text
/create-verification-skill
```

[`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 采访的是仓库而不是你。它自己弄清：用户会碰到什么、app 本地怎么启动、什么能驱动它（优先现成 harness，否则用 browser + CDP、PTY 或纯 HTTP）、什么证据能证明行为、以及两个实例能否并排运行。只有代码答不上来的它才问你。

它写出 `.cursor/skills/verify-<app>/`——面向 agent 的说明，含确切的 Launch、Doctor、Drive、Evidence、Cleanup 各节，它交付的脚本放在 Helpers，外加 `features/` 下的 feature map，索引 app 会做什么、什么结果能证明每个 feature 正常。这个 skill 自带一个[完整的 feature-map 示例](../../skills/create-verification-skill/references/feature-map-example/)：一个 README 索引加每个 feature 一个文件，使用四个必备 H2。交付前，生成器会把 skill 端到端证明一遍：启动、doctor 检查、驱动一个 feature、捕获证据、清理，然后确认证据在清理之后还在。如果这次证明失败，就别用它的产物。

从那以后，"在 app 里验证"就是这个仓库里任何 agent 都能执行的一步，不再需要 setup 对话。想要特定形式的证明时，在 prompt 里点名：

```text
/poteto-mode 构建 bulk-archive 动作。用 /verify-<app> 验证改动，给我视频和截图作为证明。
```

```text
/poteto-mode 用 /verify-<app> 复现这个。如果 main 上能复现，修好它，给我一段视频作为证明。
```

verify skill 能跑之后，一个 [`/swarm`](../../skills/swarm/SKILL.md) 可以按 feature-map 条目拆分一次完整 pass 并汇总结果。verifier 的 swarm 也能在足够大的样本上确认性能收益，或在 PR 交付前对 app 做回归 fuzz。

把 verification skill 当基础设施，不是一次性的东西。提交它，让团队里每个人、每个 agent 用同一种方式驱动 app。然后[造杠杆](../../skills/principle-build-the-lever/SKILL.md)。agent 一直在写一次性脚本来点 app 时，要一个小的 control CLI，让 skill 去调它。agent 花更少 token，每次运行都可重复。agent 用得好的 CLI 有这些特征：

- 少量可组合的命令，每条都做真工作，而不是很多很薄的命令。
- 破坏性操作有 `--dry-run`。
- 子命令逐步露出功能，而不是一次全倒出来。
- 错误消息说该改做什么。
- 丰富的 `--help`。
- 机器可读的输出，例如 JSON。

顺手把开发环境也做成可重复的：种子数据、测试用户，以及一条每次都同样把环境拉起来的命令。

## 让 verification skill 保持诚实

app 会变，feature map 会过期。至少每天跑一次，最好放进定时 automation，免得靠人记得：

```text
/maintain-verification-skill
```

[`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md) 审计生成的 skill：每个 feature 一个只读 source reader 并行扫描，然后一次实机 pass 驱动每个已映射 feature。它必定以三种结局之一收场：`clean` 表示覆盖完整、无需交付；`changed` 表示产出一个只含已证实修正的 PR，且只动 verification skill 自己的目录；`blocked` 指明阻塞物。它从不编辑产品代码。如果实机 pass 抓到产品 regression，它会报告 regression，而不是在文档里粉饰过去。

## 用形式化验证 skill 证明一个性质

verification skill 证明你驱动过的路径。有些 bug 住在没人驱动的路径上：两次重试重叠、写到一半锁过期、状态变更乱序到达。测试很少够到这些情形。对这种 bug 代价很高的代码，运行：

```text
/create-formal-verification-skill
```

[`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 从代码里挑目标：代码做出的一个承诺，破坏它会伤害用户，而测试很少够到破坏它的那个情形。它挑最强的目标，不是最好验证的。也可以点名一个区域或 bug 从那里开始：

```text
/create-formal-verification-skill job 租约和重试逻辑。一个 job 绝不能同时跑两次。
```

问题决定工具。事件能不能按坏顺序发生，适合用模型检查器检查设计的小模型，任何语言默认用 TLA+。代码对每个输入的行为是否成立，适合用跑在代码上的验证器。你的语言没有验证器时，agent 会说明，并用生成的输入测真实代码，而不是手写函数的模型。每个规模都必须成立的性质可能需要证明。agent 会告诉你选了哪个工具、为什么。

它验证一个性质，并在代码的坏变体上展示这个性质失败，因为你从没见过失败的检查什么也证明不了。当前代码已经破坏性质时，你拿到的反例是用你代码的术语写成的短步骤序列。性质保持原样陈述，所以发现仍然是发现。你不要求的话，产品代码不变。

它写一个项目本地 skill，告诉下一个 agent：改动有没有碰到已验证的代码、怎么用一条命令跑检查、怎么区分真 bug 和建模错误。交付前，生成器在一次会破坏性质的草稿改动上按这个 skill 走一遍，检查必须抓住它。交接说明验证了什么、用什么工具和边界、检查发现了什么、没覆盖什么。通过覆盖的是模型或边界，不是整个系统。

这个 skill 还记录每次检查覆盖哪段代码，以及检查上次和代码对上的 commit。跳过这个 skill 的合并和重构，会让检查在一份已经不存在的代码描述上继续通过。之后跑 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。它按代码更新验证、重跑、展示每个更新后的检查仍能失败，并告诉你每个失败是验证漂移还是代码 bug。

## 把行为画成 statechart

模型术语里的反例说服的是你。拥有这个行为的 PM 或设计师需要用他们的术语看见它。运行：

```text
/statechart 用户离线编辑笔记时看到什么
```

[`/statechart`](../../skills/statechart/SKILL.md) 画一张用户看到什么的 Mermaid statechart，从图从 TLA+ 模型生成，所以图和被检查的模型不会漂开。读者的规则（"离线时你永远看不到 Synced"）变成不变量。图标出破坏规则的每个状态，报告用读者的话给出到那里的最短路径。交接前，agent 在真实代码里复现每条 bug 路径，所以建模错误不会作为 bug 交到读者手里。它也会把 Lean 4 证明编译成引理依赖流程图和证明树，标出未证明缺口、失败步骤、native 代码和自定义公理。

## 开 PR

```text
/poteto-mode 开 pr。小的有序 commit，描述里带证据。
```

[Opening a PR playbook](../../skills/poteto-mode/playbooks/opening-a-pr.md) 在 worktree 里工作，把工作 rebase 成小的有序 commit，清理 diff，unslop 文字，然后返回 PR 链接。五个窄 PR 胜过一个胖 PR，stacked 跟进胜过一个不断长大的 branch。

## 用 Babysit 把 PR 推进到可合并

开着的 PR 会立刻开始积攒阻塞物：check 失败、reviewer 评论、主干前移。把这种 churn 交给 [Babysit playbook](../../skills/poteto-mode/playbooks/babysit.md)：

```text
/poteto-mode babysit 这个 pr。弄绿它。
```

Babysit 用自带的 watcher 盯 PR，按顺序处理阻塞物：先冲突，再 review 讨论串，再 CI。每一批已知修复攒成一次 push，让 check 只重启一次而不是每修一处重启一次。评论分诊是怀疑论的——人类和 bot 会把真正的抓捕和噪音塞进同一个列表。真发现得到修复，噪音被驳回并把反证贴在讨论串里。只想要状态时，问小一点，Babysit 会回答而不启动循环：

```text
/poteto-mode 看看 pr 123。还有什么没处理的吗？
```

Babysit 在 merge-ready 处停手。它永远不合并——即使全绿——因为合并是另一个决策。

## 用 Shipping 落地 stack

绿不等于安全。准备好落地时，明说：

```text
/poteto-mode land the stack。
```

[Shipping playbook](../../skills/poteto-mode/playbooks/shipping.md) 在武装任何东西之前独立验证每个 PR：每个 PR 配一个新 agent 当场证明行为，评判改动的人从来不是写它的人。然后 Shipping 只把自底向上连续已验证的部分落地，一次一个 PR，默认走 GitHub、其 CLI 可用时走 Origin，并报告第一个断链的 PR。压在未验证 PR 上面的已验证 PR 会等着——合并它会把缺口一起带进去。

下一页：[睡觉时让工作继续跑](./07-overnight.md)。
