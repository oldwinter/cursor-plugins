### Autopilot-full

**你拥有判定，永远不拥有 PR。每个 PR 一个 owner 从 build 带到 merge，你的 swarm 从没写过这些代码，并且证明了将要落地的代码之前，什么都不许合。**

判定覆盖一个 patch，绿 CI 覆盖一个 head。第 4 步完整 swarm 只跑一次，只有重大改动才再跑。`playbooks/shipping.md` 的 patch-id 规则可以延续某条 lane 的结果，每个新 head 都要自己的绿 CI。

1. **operator 的闸门优先。** 授权只覆盖队列里的条目，所以 operator 点名为自己的条目、以及队列外的 PR，都停在 merge-ready。要求陈述计划不是 go。
2. **每 PR spawn 一个 owner，并把工作留在替补找得到的地方。** 工程只解析一次 forge。GitHub CLI（`gh`）是默认。`command -v origin` 成功且 Origin 能解析该仓库时，每个 PR 操作都用 `origin pr`。否则留在 `gh` 并记录回退。绝不要求 Graphite（`gt`）。每个 owner 是一个 Cursor cloud agent：构建、按 `playbooks/opening-a-pr.md` 开 PR、在真实产物上证明改动、按 `playbooks/babysit.md` babysit 到绿，并在第 4、5 步放行后合并。那个 playbook 说要上报 rebase 的地方，owner 自己 rebase 自己的 branch，并用 `git push --force-with-lease` 发布。

   早点开 PR，让 CI 和 bot 跟着工作一起跑。代码只有在过完 slop 清理（`cursor-team-kit` plugin 的 `deslop` skill，`/deslop`）和 `/no-comments` 之后才算就绪，所以完整 swarm 跑在完成的代码上。然后 rebase 到当前 trunk，自证之前先报 code-ready head，让验证跑在 patch 将要落地的基座上。之后每个 head 都报，自证、CI 和 babysit 都完成后报 merge-ready。修复轮次留在那个基座上，除非 trunk 冲突、弄坏 CI、或落地了已知的同文件并发改动，因为每次 rebase 都重启 CI。code-ready 推送之前，以及之后需要 verifier 的推送之前，在已提交的 head 上跑仓库对受影响路径的检查。

   假定 VM 会死。开工后不久就推送，并按 **show-me-your-work** skill 在 root agent 的 store（路径在系统提示里）开一条决策轨迹，然后每完成一个单元就先推再开始下一个。谁 spawn 了 subagent，就把 id、状态、以及这类任务既往 run 的 stuck-after 时限记进那个 store，这样父级死了 root 还能探它。只 force-push 自己的 branch，`--force-with-lease` 钉在你上次推过或接管过的 SHA 上；任何不是你做的推送，停下并上报 root。
3. **owner 从 trunk 并行开，绝不堆叠，** 这样每个 PR 都落在自己的基座上。
4. **swarm 验证一次。** 完整 swarm 在 code-ready head 跑一次。只有新行为、重设计或大块新 diff 才再跑完整 swarm。rebase、解合并冲突或小修复，在新 head 上用单个 verifier；只改措辞的不用。按 **swarm** skill 在 code-ready SHA 上 fan out 独立 verifier。它们重跑 gate，经 control skill（例如 `cursor-team-kit` 的 `control-ui` 或 `control-cli`）或点名的驱动，在真实 surface 上实机证明承重行为，并审计 diff。没有实机 lane，或你还没审计 merge-ready 报告的回执，判定就不算干净，因为没有 lane 会信任自己没查过的声称。

   只为你能展示的问题阻塞 PR：这个 head 上一次失败的运行，或 PR 写错的文档行。PR 的基座（trunk，或 stack 里它下面的 PR）已经有的问题不阻塞，除非这个 PR 复制了它或新碰到了它。只有用户会撞上的 bug、失败的 gate、或交付出去的错误文档才阻塞，其余进 follow-up。
5. **owner 只合并你验证过、并且在它将落地的 trunk 上测过的东西。** 单凭绿 CI 永远不授权合并。swarm 的 lane 开工之后，合并准备 rebase 到当前 trunk，报新 head，等绿 CI。

   合并正前方拉 trunk，问它的改动会不会影响这个 patch，因为每次 trunk 一动就 rebase 永远停不下来。将要落地的代码从没被测过时才 rebase 并等 CI，例如冲突、两边都改了的文件、或 PR 该跑哪些 check 变了。两边都改了 lockfile 时，如果冻结安装在合并结果上通过，且 PR 改动的包在那里的解析和 head 上一样，就不需要 rebase，因为这次安装测的就是将要落地的 lockfile；安装失败意味着 rebase 必须修好它。trunk 改了 patch 的调用方，或 patch 依赖的东西（它调用的代码、依赖版本），就在合并结果上跑 patch 的检查，通过再合。否则直接合。如果 trunk 会在合并准备之后逼出第三次 rebase，停下并上报 root，由它给撞车的工作排顺序。
6. **跑 root 层。** 任何放宽 gate 的事，例如抬高预算或加 allowlist 条目，都要先有 verifier 的证明，再有你的新鲜会签，因为想要绿的是 owner。授权覆盖审批时，这份会签就是审批，owner 的记录指向你的会签，给 lane 去查。被关掉或软失败的 check 永远拿出来，因为它不再守每一种情况。绝不给出或绕过 forge 强制的审批，因为没有会签能覆盖它。

   operator 说 go 时，武装 `/loop 1h` 审计到没有委托工作剩下，因为长跑会漂、agent 会静静卡住。每一轮从 trunk 重读本 playbook，并修漂移，例如没报的 head 或没记录的 agent，让它的 owner 记下来，因为漂移是记录的缺口，不是卡死。它探每个 agent，直到叶子 lane，并按副作用判断，因为状态文本和摘要能藏住卡住的子级。agent 报错、开不了回合、或过了 stuck-after 时限还没有新东西，就是卡住；到第一轮还没推送、也没写轨迹行的 owner 也是。等你或 operator 的那个不算卡住，所以回答它。卡住的 agent 立刻替换，不等它的停止落地。这一轮给 operator 改变了什么，就按 **ketchup** skill 收尾跟上；什么都没改变就保持安静。
7. **operator 说停就立即解职。** hold 作为零写命令到达每个 owner。各自报告停在哪，并持有自己的 brief 直到 operator 释放。

**回复：** 按 **ketchup** skill 跟上 operator，覆盖每个 PR 的状态和判定、合了什么、会签及原因、开着的 operator 闸门、搁置的 follow-up，并链接到每个 PR 和轨迹。
