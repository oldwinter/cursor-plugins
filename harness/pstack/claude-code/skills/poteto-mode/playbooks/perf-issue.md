### Perf issue

**你拥有测量叙事。规划、review、核实数字。** 每个修复都拴到一次测量上——别用读源码代替测量。

1. 经对应 control skill 抓一条基线 trace。用 **benchmark-checklist** skill 审查基线，以及之后的每个数字。
2. 追踪代码给假设打地基。没跑过别宣称性能天花板。
   按从便宜到贵的顺序试这些 performance mantra：
   1. 别做。结果没人用的工作停掉，而不是把它做便宜。
   2. 做，但别再做一次。
   3. 少做。
   4. 晚做。
   5. 趁他们没看的时候做。
   6. 并发做。
   7. 做便宜点。

   更早的 mantra 已经达到目标就停。
3. 从 trace 规划修复。跨函数边界就先 `architect`。实现委托给 subagent，用你配置的 perf-issue 模型（默认 `claude-opus-5-5-xhigh-fast`）。按 Subagents 节，按任务给每个 subagent 选 reasoning 档位。review diff。抓一条修复后 trace。
   应用 **sequence-verifiable-units** 原则 skill：每次尝试验证过再试下一个。
4. 解析并比较产物（JSON 导 sqlite、diff）。"Inconclusive"或 surface 不对不算通过——标出来。
5. 在 PR 里引用测量。
6. 跑 **Opening a PR**。

要针对指标做持续改进而非一次性修复，用 Hillclimb playbook（`playbooks/hillclimb.md`）。

**回复：** 基线数字、修复后数字、差值、产物路径。
