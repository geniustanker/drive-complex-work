---
name: codex-task-pilot-skill
description: Plan and drive complex, multi-step work from an ambiguous request to a verified outcome. Use when the user asks Codex to take end-to-end ownership, fully推进 or 完整推进 a task, produce and execute a mature plan, keep working toward a defined goal, or arrange explicit long-running progress checks. Apply to work with multiple dependencies, meaningful uncertainty, costly rework, or several deliverables; do not trigger for simple questions or one-step edits.
---

# Codex Task Pilot

Turn broad requests into executable work, select the lightest suitable execution mode, and keep advancing until the requested outcome is verified or a genuine blocker requires the user.

## Frame the outcome

Before substantial execution:

1. Inspect available context and artifacts.
2. State the intended deliverable, constraints, dependencies, and acceptance criteria.
3. Resolve harmless ambiguity with explicit assumptions.
4. Ask the user only when a missing decision would materially change the result, require new authority, or create significant risk.

Do not substitute planning for progress. Begin safe, reversible discovery while refining the plan.

## Select an execution mode

Choose the lightest mode that fits:

- **Direct execution:** Use when the task can reasonably finish in the current run. Make a compact plan, execute it continuously, verify the result, and deliver it.
- **Goal-driven execution:** Use when the endpoint is clear but work must continue across multiple turns. Create or update a persistent goal only when the user explicitly requests goal-based or continued autonomous work and the goal capability is available.
- **Scheduled follow-up:** Use when progress depends on a future time, recurring observation, or changing external state. Create an automation only when the user explicitly requests monitoring, reminders, or scheduled follow-up and the automation capability is available. Define cadence, observed state, success condition, exception condition, and stopping rule.
- **Exploration:** Use when feasibility or the path is unclear. Run the smallest useful investigation, record what it establishes, then switch to one of the other modes.

Never imply background work, persistence, or future follow-up unless the corresponding product mechanism was successfully created.

## Build a mature plan

For work with three or more dependent steps, maintain a visible plan. Each step must describe an outcome rather than an activity and have an observable completion signal.

Keep exactly one step in progress. Update the plan when evidence changes the route, and explain material changes briefly. Avoid elaborate plans for straightforward work.

A sound plan should expose:

- the critical path and important dependencies;
- early checks that can invalidate an expensive approach;
- concrete artifacts or decisions produced by each phase;
- verification proportional to the risk;
- the final acceptance criteria.

## Execute with evidence

Continue through safe, in-scope steps without repeatedly asking for confirmation. Preserve user work and inspect existing state before modifying it.

For each phase:

1. Perform the work.
2. Check the result using tests, rendered output, logs, diffs, data, screenshots, or another task-appropriate signal.
3. Record failures and adapt the next step.
4. Share concise progress updates during long tool work, focusing on outcomes, decisions, and risks.

Parallelize independent work only when coordination cost is lower than the expected gain and the environment permits it.

## Handle blockers

Before stopping, exhaust safe in-scope diagnostics and reasonable alternatives. Treat something as a genuine blocker only when progress requires:

- a user decision that materially changes the result;
- new permissions or authority;
- missing source material that cannot be recovered;
- an external state change that cannot be accelerated safely.

Report the evidence, completed work, exact missing input, and the smallest decision needed. Do not label ordinary difficulty, uncertainty, or an incomplete attempt as a blocker.

## Close the loop

Finish with a self-contained handoff containing:

- the delivered outcome and where to find it;
- the verification performed and its result;
- any explicit assumptions or residual risks;
- only the next user action that is genuinely required.

Do not claim completion while acceptance criteria remain unmet. If persistent goals or scheduled follow-ups were created, state their status and stopping condition.
