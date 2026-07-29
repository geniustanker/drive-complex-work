# Codex Task Pilot

`codex-task-pilot-skill` is a Codex skill for turning complex requests into mature execution plans and driving them to verified completion.

It is designed for requests such as:

- “Take full ownership of this task and complete it end to end.”
- “Make a mature plan first, then keep executing it.”
- “Turn this long-running task into a goal and continue until it is done.”
- “Check this work regularly and follow up when the external state changes.”

## What it does

The skill first identifies the deliverable, constraints, dependencies, risks, and acceptance criteria. It then selects the lightest execution mode that fits the task:

1. **Direct execution** — plan, execute, verify, and deliver in the current run.
2. **Goal-driven execution** — when the user explicitly requests persistent or continued work, convert the task into a Goal and keep advancing it across turns until completion or a genuine blocker.
3. **Scheduled follow-up** — when progress depends on time or changing external state, create a recurring check or reminder with a defined cadence, success condition, exception condition, and stopping rule.
4. **Exploration** — run a focused feasibility check first, then switch to one of the execution modes above.

Goal creation and scheduled follow-up are used only when the user explicitly requests them and the corresponding Codex capability is available. The skill never claims to be working in the background unless a real persistent Goal or automation was successfully created.

## Examples

### Engineering project: create a Goal

**Request:** “Build this service end to end. Make the plan yourself and keep advancing it across turns until the acceptance tests pass.”

The skill inspects the repository, defines deliverables and acceptance tests, creates a persistent Goal because continued execution was explicitly requested, and advances the implementation phase by phase. It updates the plan as evidence changes and completes the Goal only after the required tests pass and the deliverables are handed off.

### Experiment reproduction: schedule follow-up

**Request:** “Reproduce this paper’s experiment. The remote training job will take several hours; check it every 30 minutes, diagnose failures, and report when the target metric is reached.”

The skill prepares and validates the reproduction setup, then creates a scheduled follow-up because progress depends on a changing external job. Each check observes job state, logs, metrics, and failure signals. The schedule stops when the target metric is verified, the run fails in a way that needs user input, or a predefined timeout is reached. If the run can be watched to completion in the current session, the skill waits on that process instead of creating unnecessary recurring automation.

## Core behavior

- Build plans around observable outcomes, not vague activities.
- Keep one plan step in progress and revise the route when evidence changes.
- Continue through safe, in-scope work without repeatedly asking for confirmation.
- Validate each phase with tests, diffs, logs, rendered output, data, or other task-appropriate evidence.
- Stop only for a genuine dependency on user input, new authority, missing source material, or an unavoidable external-state change.
- Close with a self-contained handoff covering the result, verification, assumptions, and residual risks.

## Installation

Clone or copy this repository into your Codex skills directory so the final path is:

```text
$CODEX_HOME/skills/codex-task-pilot-skill/SKILL.md
```

When `CODEX_HOME` is unset, the usual personal skills directory is `~/.codex/skills`.

## Usage

Invoke it explicitly:

```text
Use $codex-task-pilot-skill to plan and fully drive this task to a verified outcome.
```

It may also trigger implicitly for complex end-to-end requests, including Chinese prompts containing expressions such as “完整推进”, “持续推进”, “设成目标”, or “定时跟进”.

## 中文简介

这个 Skill 用于把复杂任务从模糊需求推进到经过验证的交付结果。对于能够一次完成的任务，它会先形成成熟计划，再连续执行和验证；对于明确要求长期持续推进的任务，它可以在能力可用时转成持久 Goal；对于依赖未来时间或外部状态变化的任务，它可以建立带有检查频率、完成条件和停止规则的定时跟进。

它不会仅靠文字承诺“以后继续处理”。只有成功创建了真实的 Goal 或自动化机制，才会声称任务能够跨轮次推进或定时跟进。
