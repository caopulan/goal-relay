# Goal Relay

> Relay long-running Codex goals into sparse heartbeat monitors without burning tokens.

<p>
  <img alt="Codex skill" src="https://img.shields.io/badge/Codex-skill-111827">
  <img alt="Language" src="https://img.shields.io/badge/language-English%20%2B%20Chinese-blue">
  <img alt="Status" src="https://img.shields.io/badge/status-usable-brightgreen">
</p>

**English** | [中文](#中文)

## Why this exists

Goal mode is great when Codex should keep pushing until a real objective is done. But long-running experiments have a different shape: after Codex launches the run, the next useful action often depends on time, logs, metrics, or external state.

If the goal stays active during that waiting period, heartbeat-style wakeups can become surprisingly expensive. Codex may wake, see the active goal, receive a hidden continuation prompt, inspect the experiment again, and keep doing that far more often than the experiment can produce meaningful new evidence.

`goal-relay` is a small Codex skill that teaches a better lifecycle:

1. Use goal mode for the active execution phase.
2. When the task reaches a real wait, install a sparse heartbeat automation.
3. Put the parent objective, evidence paths, and re-goal rules in the heartbeat prompt.
4. Mark the current execution goal complete.
5. On later heartbeats, start a new goal only when sustained Codex work is needed again.

## The bug-shaped behavior

The issue is not that Codex is "wrong" to continue goals. The continuation behavior is intentional.

From the Codex source inspected for this skill:

- `core/src/goals.rs` can start an idle active-goal continuation through `MaybeContinueIfIdle`.
- `app-server/src/request_processors/thread_lifecycle.rs` calls `continue_active_goal_if_idle()` after a running-thread resume when goal updates are emitted.
- `core/templates/goals/continuation.md` tells Codex to keep the full objective active unless completion is actually proven.

That is exactly what you want while Codex is doing real work. It is exactly what you do not want while a 6-hour experiment is simply training.

### Before

```text
User goal:
Run the experiment and monitor it.

Codex:
launches experiment
keeps active goal open
heartbeat resumes thread
hidden goal continuation fires
Codex checks logs again
heartbeat resumes thread
hidden goal continuation fires again
...
```

### After

```text
User goal:
Run the experiment and monitor it.

Codex:
launches experiment
creates heartbeat monitor
stores objective + evidence + re-goal policy in automation
marks current execution goal complete

Heartbeat:
checks only at useful cadence
does not create a new goal if nothing material changed
creates a new goal only when debugging, analysis, restart, or finalization needs real work
```

## What the skill does

`goal-relay` gives future Codex sessions a concrete operating pattern for long-horizon tasks:

- 🧭 **Clear phase boundary** — active goal for active work, heartbeat for waiting.
- ⏱️ **Cadence discipline** — monitor based on expected signal rate, not anxiety.
- 🔁 **Re-goal rules** — create a new goal only when work is needed again.
- 🧾 **Self-contained monitor prompts** — heartbeat runs can recover context from evidence, not hidden memory.
- 🔒 **No mock handoffs** — the launched job must be real and inspectable.

## Installation

### From GitHub

```bash
git clone https://github.com/caopulan/goal-relay.git
mkdir -p ~/.codex/skills
cp -R goal-relay/goal-relay ~/.codex/skills/goal-relay
```

### From this local checkout

```bash
mkdir -p ~/.codex/skills
cp -R /Users/chunqiu/Documents/Codex/2026-05-27/goal-heartbeat-session-token-goal-codex/goal-relay ~/.codex/skills/goal-relay
```

Then start a new Codex session or refresh skills so `$goal-relay` appears.

## Quick start

Use it when starting or supervising a long-running job:

```text
Use $goal-relay to launch this experiment, monitor it every 30 minutes, and restart goal mode only if the results need debugging or follow-up work.
```

The skill will push Codex toward a monitor prompt with this shape:

```text
Parent objective:
<the user's full long-horizon objective>

Current state:
<what was launched, when, where, and by which command>

Evidence to inspect:
- <log path>
- <output directory>
- <success verifier>
- <failure signals>

On each heartbeat:
1. Inspect authoritative current state.
2. If nothing material changed, stay brief and do not create a goal.
3. If long-horizon work is needed, create a new goal with the parent objective and current evidence.
4. Relay again when the task reaches another external wait.
```

## When to use it

Use `goal-relay` for:

- training runs and benchmarks
- evaluation jobs
- long CI/build pipelines
- crawlers and data generation
- overnight experiments
- external review or queue waits
- any goal-mode task that transitions into periodic monitoring

Do not use it for short tasks Codex can finish and verify in the same turn.

## Repository layout

```text
goal-relay/
  SKILL.md             # The actual Codex skill
  agents/openai.yaml   # Codex UI metadata
README.md              # This explanation
```

## License

No license has been selected yet. Add one before encouraging broad external reuse.

---

# 中文

> 把长时间运行的 Codex Goal 交接给低频 Heartbeat 监控，避免无意义烧 token。

## 为什么需要这个 skill

Goal mode 很适合让 Codex 持续推进一个真实目标。但长时间实验不是一直需要 Codex 工作的任务：Codex 把实验跑起来以后，下一步通常要等日志、指标、训练状态、CI、队列或者外部系统产生新证据。

问题在于，如果这个等待阶段里 goal 仍然保持 active，heartbeat 的周期性唤醒就可能变得很贵。Codex 会被唤醒，看到 active goal，收到隐藏的 continuation prompt，然后又去检查一次实验。实验还没产生新信息，Codex 却已经在反复消耗 token。

`goal-relay` 解决的是这个生命周期问题：

1. 用 goal mode 完成当前主动执行阶段。
2. 一旦进入真实等待期，就设置低频 heartbeat automation。
3. 在 heartbeat prompt 里写清楚原始目标、当前状态、证据路径和重新创建 goal 的规则。
4. 把当前执行阶段的 goal 标记完成。
5. 后续 heartbeat 只有在需要持续 Codex 工作时，才重新创建新的 goal。

## 这个问题为什么会发生

这不是 Codex "乱继续"，而是 goal continuation 的设计结果。

这次分析 Codex 源码时看到：

- `core/src/goals.rs` 可以通过 `MaybeContinueIfIdle` 启动 idle active-goal continuation。
- `app-server/src/request_processors/thread_lifecycle.rs` 在 running-thread resume 后会调用 `continue_active_goal_if_idle()`。
- `core/templates/goals/continuation.md` 会告诉 Codex：除非完成已经被证明，否则要继续保留完整目标并推进。

这对主动工作期是正确的。  
但对一个需要等 6 小时的训练任务来说，它会把 "定期监控" 变成 "频繁继续 goal"。

## 它改变了什么

`goal-relay` 让 Codex 学会一个更适合 long-horizon task 的节奏：

- 🧭 **阶段边界清晰**：执行时用 goal，等待时交给 heartbeat。
- ⏱️ **监控频率合理**：按信号产生速度设置频率，而不是焦虑式检查。
- 🔁 **按需重启 goal**：只有需要 debug、分析、重跑、总结时才创建新 goal。
- 🧾 **监控 prompt 自包含**：heartbeat 靠日志和路径恢复上下文，而不是依赖隐藏记忆。
- 🔒 **不做 mock**：必须真的跑起来，并留下可检查证据。

## 安装

### 从 GitHub 安装

```bash
git clone https://github.com/caopulan/goal-relay.git
mkdir -p ~/.codex/skills
cp -R goal-relay/goal-relay ~/.codex/skills/goal-relay
```

### 从本地当前目录安装

```bash
mkdir -p ~/.codex/skills
cp -R /Users/chunqiu/Documents/Codex/2026-05-27/goal-heartbeat-session-token-goal-codex/goal-relay ~/.codex/skills/goal-relay
```

然后新开一个 Codex session，或刷新 skills，让 `$goal-relay` 出现在可用 skill 里。

## 快速使用

```text
Use $goal-relay to launch this experiment, monitor it every 30 minutes, and restart goal mode only if the results need debugging or follow-up work.
```

更自然的中文说法也可以是：

```text
用 $goal-relay 把这个实验跑起来，进入等待期后每 30 分钟检查一次，只有需要 debug 或继续分析时才重新开 goal。
```

## 适用场景

适合：

- 训练任务和 benchmark
- evaluation job
- 长时间 CI/build pipeline
- crawler 和数据生成
- 隔夜实验
- 外部队列、审核或等待
- 任何 goal mode 任务进入周期性监控阶段的情况

不适合：Codex 能在当前 turn 里直接完成并验证的短任务。

## 仓库结构

```text
goal-relay/
  SKILL.md             # 真正的 Codex skill
  agents/openai.yaml   # Codex UI 元信息
README.md              # 这份说明
```

## License

目前还没有选择 license。要公开推广前，建议补一个明确的 license。
