### Autopilot-stack

跑 Autopilot-full playbook，但不要合并。

1. **代替第 5 步，停在已验证。** 每个 PR 在当前 head 上已验证且全绿就停，然后把 PR 交给 operator。交接之后，没有 operator 的 go，谁都不推。每一轮 loop tick 的 prompt 都点名这个文件，所以每一轮都看得到不合并的规则。
2. **只有当一个 PR 建在另一个 PR 之上时才堆叠。** 这是第 3 步的唯一例外。按 `playbooks/opening-a-pr.md`，把 PR 的基座设成另一个 PR 的 branch，而不是 trunk。代替第 2 步 rebase 到 trunk 的做法，每个 PR rebase 到父 PR 的 branch，stack 根部 rebase 到 trunk。下层 PR 有了新 head，就 restack 其上的 PR；restack 后 `git patch-id` 没变的 PR 保留判定。

**回复：** 列出每个 PR 及其判定，代替“合并了什么”。
