---
name: swarm
description: "Fan out N 个并行 worker，等它们全部返回，交回一份报告。用于 /swarm、'swarm this'，或并行覆盖、race、gauntlet 和探索。"
disable-model-invocation: true
---

# Swarm

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

## 开始

在启动任何东西之前，开一个每阶段一条的 todolist。

1. Frame
2. Fan out
3. Aggregate
4. Report

## Phase A：Frame

1. 声明 done 谓词，以及 swarm 必须交回的制品或报告。
2. 选形态。切成切片、让 N 个 worker 跑同一份 brief 的 race，或混合。对 race 或混合形态，spawn 之前先声明 `first pass`、`rank all` 或 `best-of`。
3. worker 模型取 `~/.cursor/rules/pstack-models.mdc` 里 `swarm workers` 那一行。规则或这一行不在，用 `claude-opus-5-5-high-fast`。`auto` 或 `inherit-parent` 时省略 `model`，让 worker 跑在父模型上。Task 工具拒绝某个 slug 时用默认值并说明。默认值也被拒绝时，用它报错里同族最接近的合法 slug。模型 race 要事先点名每个分支的模型。按 **poteto-mode** skill 的 Subagents 节，按任务给每个 subagent 选 reasoning 档位。
4. worker 要写东西时，给每个 worker 自己的可写输出。worker 验证或测量 commit 时，每份 brief 点名确切 SHA。测量 brief 还要点名方法（样本数、一个样本是什么、顺序）。worker 把两者都写进结果。

## Phase B：Fan out

在一条消息里 spawn 全部 N 个 worker：`subagent_type: generalPurpose`、`environment: "cloud"`、`run_in_background: true`，使用第 3 步的模型；`auto` 或 `inherit-parent` 时不设。只有当 worker 需要访问用户电脑上的东西时才用 `environment: "local"`。

当 worker 必须从一个非默认的已推送 branch 出发时，传 `cloud_base_branch`。

每份 brief 都要能独立成立。包含目标、scope、确切的切片或 race 分支、怎么验证、报告什么。报告用 `PASS`、`ISSUES` 或 `BLOCKED`，带证据。能证明缺陷的 worker 报 `ISSUES`，并列出它能证明的每一个问题，不只是第一个。

worker 掉队就带着 N-1 继续，并记一笔。

## Phase C：Aggregate

读最终结果。结果没记下 brief 点名的 SHA 和方法就丢掉，并重 spawn 那个 worker 一次。第二次仍缺，记一个缺口。缺口不算通过。覆盖型任务里每个必需切片都要有结果。race 应用事先声明的选拔规则：first pass、rank all 或 best-of。不要原样粘贴 worker 倾倒。

## Phase D：Report

交回一份整合的聊天内报告：一张结果表、一行问题、缺口或掉队、用过的 race 规则。
