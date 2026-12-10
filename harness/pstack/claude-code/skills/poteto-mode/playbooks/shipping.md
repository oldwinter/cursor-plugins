### Shipping

**你拥有落地的东西。独立验证每个 PR，只落从根部起连续已验证的那段，然后把手从 stack 上拿开。**

1. **解析 forge，落地前独立验证每个 PR。** GitHub CLI（`gh`）是默认。`command -v origin` 成功且 Origin 能解析该仓库时，每个 PR 操作都用 `origin pr`。否则留在 `gh` 并记录回退。绝不要求 Graphite（`gt`）。每 PR 一个 verifier，每个都是 Cursor cloud agent，用匹配的 control skill（例如 `cursor-team-kit` 的 `control-ui` 或 `control-cli`）按用户会用的方式跑这次改动，对比 parent 与 head，并在该 PR 上发 `PASS`、`PASS+NOTES` 或 `FAIL`。只有没写过这代码的 agent 给出的判定才算数，因为作者检查的是自己打算建的东西。CI 绿和机器人 review 通过都不是判定，因为它们都没有按用户会用的方式跑这次改动。
2. **只落从底部起连续已验证的那段。** 从最低的未合并 PR 往上走，在第一个没有 `PASS` 或 `PASS+NOTES` 的地方停。它下面的 PR 是这一段，最上面那个是天花板。坐在未验证 PR 之上的已验证 PR 要等，因为它落地离不开下面的代码。branch 既不含也不需要那段代码的 PR，可以挪到 trunk 上自己落地。它要先有一份新判定，因为旧判定是在那段代码垫在下面时跑的，而 trunk 没有它。
3. **复查判定仍描述这份代码。** 判定覆盖的是 patch，链式 rebase 会把其上每个 PR 挪到新 SHA，同时不让任何 check 失败。信任旧判定之前，比较判定 SHA 和当前 head 的 `git patch-id`。patch 只在测试、文档或 lint 配置上不同时，某条 lane 的结果仍然成立，前提是它跑的东西在两个 SHA 上除噪声外构建结果相同。噪声是判定 SHA 自己连建两次也会出现的差异，或嵌进去的 commit SHA。每种噪声都连同文件报出来，让读者能核对这个判断。改动本身仍要新的 check 和 review，因为旧判定从没见过它。没有构建产物的 lane（例如 dev server）证明不了这一点，所以重跑它，其他漂移过的东西也重新验证。
4. **自底向上，一次落一个 PR。** 永远合并这一段里最低的未合并 PR：`origin pr merge <pr>` 或 `gh pr merge <pr> --squash`。Origin 上这条普通命令还会合并你点名的 PR 之下的每一个；GitHub 上 base 仍是父 branch 的 PR 会并进那个 branch，而不是 trunk。读回 PR 看结果（`origin pr view <pr>` 或 `gh pr view <pr> --json state,mergedAt,baseRefName`），因为 merge queue 只是把 PR 入队时，合并命令也可能报成功，而请求了 auto-merge 不等于已合并。落地的 PR 读起来是 merged，且 base 是 trunk，不是父 branch。只在判定覆盖当前 head 的 PR 上武装 `--auto`（Origin merge-when-ready 或 GitHub auto-merge），因为它会落地任何已就绪的 head。一次合并落地后，把 base 曾是已合并 branch 的 PR retarget 到 trunk（`origin pr edit <pr> --base <trunk>` 或 `gh pr edit <pr> --base <trunk>`），把 patch 挪到合并结果上，用 `--force-with-lease` 推送。判定覆盖的是 patch 不是 commit，所以第 3 步的 patch-id 规则决定判定是否还在。check 通过且判定还在，再合并它。
5. **落地期间别动 stack。** 第 4 步对下一个 PR 的移动，是对 branch 或 base 的唯一改动，因为合并会落地那一刻 branch 和 base 上有的任何东西，有没有判定都一样。GitHub 上用 `/loop` 跑 `scripts/watch-pr/watch-pr --queued-stack`，直到它在天花板报 `COMPLETE`。把这一段的 PR 号自底向上放进 `--stack-prs`，每次重启 watcher 都传同一份清单。Origin 上，每次 `origin pr checks <pr> --watch` 返回就用 `origin pr view <pr> --checks` 重读当前 PR，直到天花板读作 merged。父级合并后 base 挪到 trunk 是预期，不是要修的损坏。合并卡住时，先弄清原因再改任何东西。
6. **停在天花板。** 延长这一段需要新判定，所以是从第 1 步重新过一遍。

**回复：** 已验证段及其天花板、每个 PR 的判定及出自谁、落了什么以及你怎么确认的、下一个缺口要什么。
