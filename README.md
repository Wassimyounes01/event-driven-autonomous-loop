<!-- Event-Driven Autonomous Loop — white-label. No personal or company identifiers in this file by design. -->

<p align="center">
  <img src="assets/hero.svg" alt="Event-Driven Autonomous Loop" width="100%">
</p>

<h1 align="center">🔁 Event-Driven Autonomous Loop</h1>

Keep a small queue of jobs moving one at a time. Finishing a job tells the driver to look for the next one, so you can avoid repeatedly checking an idle queue.

## What starts the next job?

The demo queues a code change, an integration test task and a documentation update. Each simulated completion starts the next step. After the third, the driver checks for more work and returns `stop` because the queue is empty.

- **Sequence release work** — Queue the checks and documentation updates for a release. Each task gets a stable ID so the driver can recognize work already in progress.
- **Recover after a restart** — Read the saved queue before launching a worker. If a job is still marked as active, `wait` helps avoid a duplicate launch.

> [!TIP]
> Run `node examples/demo.cjs` and follow each `launch` through its completion event to the final `stop`.

The demo simulates completion immediately. In your app, the worker must report completion and your integration must wake the driver again.

## Ignore a late completion from yesterday’s job

A script that starts the next job on any “done” message can move the queue forward too soon if a delayed message arrives from an earlier run.

**Worked example** — Queue a thumbnail export followed by a gallery rebuild. Launch the first with task ID `export-2`. Deliver a completion for `export-1` by mistake. The completion call should return `null`. Ask the driver for the next action and expect `wait`. Now complete `export-2` and check that the gallery rebuild becomes available to launch.

**What you gain** — The old message cannot clear the active job. Inspect the in-flight ID before and after the matching completion to confirm the sequence.

**When to keep it simple** — A simple script is enough for two synchronous commands. Your own worker must perform the export and verify that it succeeded.

[Compare related tools](../../../genesis-suite/blob/codex/initial-release/TOOLS.md) · [Test against your current workflow](../../../genesis-suite/blob/codex/initial-release/WORKFLOWS.md)

<details>
<summary><strong>Technical overview</strong></summary>

<p align="center">
  <b>A starter kit that keeps an AI coding agent working — waking itself the moment each task finishes to pick up the next.</b><br>
  <sub>Event-driven continuation for autonomous agent sessions: a durable work queue, a completion-triggered wake, and a stop-hook that continues instead of stalling. Built for long-horizon, big-risk/big-reward work that shouldn't pause between steps.</sub>
</p>

</details>

<p align="center">
<img src="https://img.shields.io/badge/license-MIT-8B7DF0" alt="MIT">
<img src="https://img.shields.io/badge/node-%3E%3D18-8B7DF0" alt="node >= 18">
<img src="https://img.shields.io/badge/self--hosted-%240%20to%20run-8B7DF0" alt="$0 to run">
</p>

<p align="center">
<code>autonomous-agent</code> · <code>event-driven</code> · <code>durable-queue</code> · <code>self-wake</code> · <code>claude-code</code> · <code>no-idle</code>
</p>

---

## Why Event-Driven Autonomous Loop

Autonomous agents stall the moment a task ends — they wait for a timer or a human. Event-Driven Autonomous Loop closes that gap: it models work as a durable on-disk queue with exactly one task in flight, and the completion of that task IS the signal to launch the next. A timer is only a safety net, never the driver. The result is a session that keeps making progress on a backlog of heavy work without idling.

---

## What it does

| Module | What it does | Signal |
|---|---|---|
| **queue driver** | Durable on-disk work queue; one task in flight; returns only wait / launch / stop | no fourth idle state |
| **completion wake** | The finishing of the in-flight task is the wake for the next — completion is the cadence | event, not timer |
| **stop-hook** | A reference hook that continues the session on stop when the backlog isn't empty | continues, not stalls |
| **self-wake pattern** | Documented ~90s re-arm cadence via a scheduled wake, used only as a hang-catcher | timer = safety net |

---

## Architecture

```mermaid
flowchart LR
    L["launch task\n(one in flight)"] --> RUN["⚙️ work runs"]
    RUN -->|completion EVENT| N{"queue empty?"}
    N -->|no| L
    N -->|yes, after refill| STOP(["stop cleanly"])
    T["⏱️ scheduled wake\n(hang-catcher only)"] -.->|safety net| N
    classDef acc fill:#1c1836,stroke:#8B7DF0,color:#fff;
    class RUN acc;
```

---

## Quickstart

```bash
# 1. no install needed — pure Node builtins
node lib/loop-queue.cjs --help

# 2. seed a backlog and see the driver's decision
node examples/demo.cjs

# 3. read the pattern docs, then wire the stop-hook into your agent harness
cat docs/self-wake-pattern.md
```

> Event-Driven Autonomous Loop is a pattern + reference implementation for agent harnesses (it pairs naturally with Claude Code's stop-hook and scheduled-wake). The queue driver is standalone and dependency-free; the hook is an example you adapt to your runtime.

---

## See it run

<p align="center">
  <img src="assets/product.svg" alt="Event-Driven Autonomous Loop — product shot" width="100%">
</p>

---

## Repository layout

```
relay/
├── lib/
│   └── loop-queue.cjs      ← durable queue driver (wait / launch / stop)
├── hooks/
│   └── stop-hook.cjs       ← reference: continue on stop when backlog remains
├── examples/
│   └── demo.cjs            ← seed a queue, watch the decisions
└── docs/
    ├── loop-command.md     ← the /loop-style command doc
    └── self-wake-pattern.md← the ~90s completion-wake cadence explained
```

---

## Concepts

| Concept | Meaning |
|---|---|
| **Completion wake** | Finishing the in-flight task is the wake signal for the next one — the loop never sits on a timer while work exists. |
| **Queue driver** | A durable on-disk work queue; one task in flight at a time; state survives restarts. |
| **wait / launch / stop** | The only three answers the queue ever gives — there is no fourth state where the loop idles with work pending. |
| **Refill** | Before stopping, the loop asks for more work once; stop only happens on a genuinely empty backlog. |
| **Stop-hook** | A reference hook that continues the session on stop when the backlog isn't empty. |
| **Hang-catcher** | The scheduled wake exists only to catch a silently-hung task — never to drive the cadence. |

---

## Design principles

1. **Never idle by construction.** The driver has no 'sit on a timer' state — it's always wait, launch, or stop.
2. **Events drive, timers guard.** Task completion is the cadence; a scheduled wake is only a hang-catcher.
3. **One thing in flight.** Exactly one task runs at a time, tracked durably on disk, so a crash resumes cleanly.
4. **Continue, don't stall.** Stopping is a decision the backlog makes — empty stops, work continues.

---

<p align="center"><sub>Event-Driven Autonomous Loop · queue · completion-wake · never idle · MIT</sub></p>
