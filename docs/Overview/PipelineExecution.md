---
title: "How Pipelines Run"
description: >
  How DevLake schedules pipelines, stages and tasks, and the settings that control concurrency
sidebar_position: 3
---

This page describes how the DevLake server executes pipelines today, and which settings change that behaviour. It is meant for operators sizing an installation and for anyone wondering why a pipeline takes as long as it does.

## Where pipelines run

Pipelines run inside the DevLake server process (`lake`). There is no separate worker service. Earlier versions shipped an optional Temporal-based runner; it was removed in October 2023 ([#6176](https://github.com/apache/devlake/pull/6176)).

## From blueprint to pipeline

A blueprint is turned into a **plan**: a list of **stages**, each holding a list of **tasks**. One task is one plugin run against one scope, for example "collect GitLab project 42".

Data-source plugins such as GitLab, GitHub and Jira put **one scope per stage**: a connection with 500 GitLab projects produces 500 stages, one project each. Helper tasks for that scope (for example `gitextractor`) run in the same stage. When a project has several connections, their plans are merged stage by stage: the first stage of every connection runs together, then the second, and so on.

Stage *k* holds scope *k* of each connection only when no extra stages are added. In the GitLab and Azure DevOps plugins, a scope whose scope config enables `refdiff` gets a `refdiff` stage of its own right after it, which moves that connection's later scopes one stage back. The GitHub, Bitbucket and Bitbucket Server plugins place `refdiff` in the next scope's stage instead, so the numbering does not shift. Metric plugins (such as DORA) are added as stages after all data-source stages, and the project mapping stage, when there is one, comes first.

In practice, scopes of the same connection are collected **one after another**, and scopes of different connections run side by side. A project with one GitLab connection of 500 projects and one Jira connection of 20 boards runs 20 stages with a GitLab and a Jira task each, then 480 stages with a GitLab task only (without `refdiff`).

## Scheduling

```
pipeline queue  ──(PIPELINE_MAX_PARALLEL)──▶ running pipelines
running pipeline ──▶ stage 1 ──▶ stage 2 ──▶ … (one stage at a time)
running stage    ──▶ all tasks of the stage start at once
running task     ──▶ subtasks in order (collect → extract → convert …)
```

- **Pipelines.** One loop in the server takes pipelines from the queue in the database, highest `priority` first, then oldest first. At most `PIPELINE_MAX_PARALLEL` pipelines run at the same time. `0` means no practical limit (10,000). The code has no default: when the variable is unset it reads as `0`, so pipelines are not limited. The `env.example` file used by the Docker Compose setup sets it to `1`, so check your deployment (for example Helm values) if you rely on one pipeline at a time.
- **Parallel labels.** If a pipeline has a label starting with `parallel/`, no other pipeline with the same label is started until it finishes. Use this to keep two blueprints from hitting the same data source at once while still raising `PIPELINE_MAX_PARALLEL`.
- **Stages.** Stages run one after another. A stage starts when every task in the previous stage has finished.
- **Tasks.** Every task in a stage is started at the same time, each in its own goroutine. Because a stage holds at most one scope per connection, a connection collects one scope at a time within a pipeline.
- **Failures.** If a task fails, the pipeline stops after the current stage unless the blueprint has `skipOnFail` enabled, in which case later stages still run and the pipeline ends as `TASK_PARTIAL`.

## Rate limiting

API rate limits apply **per task**. Each task creates its own API client and computes its own request budget, in this order:

1. The connection's **rate limit per hour**, when set.
2. A limit the plugin reads from the data source, when the plugin supports it.
3. `API_REQUESTS_PER_HOUR` (default `18000` when unset).

Within one pipeline a connection collects one scope at a time, so its budget holds. Two tasks share a data source, and can together exceed its limit, when several connections point at the same server, or when `PIPELINE_MAX_PARALLEL` is above 1 and two pipelines use the same connection. Use `parallel/` labels to keep such pipelines apart.

`API_TIMEOUT` (default `120s`) and `API_RETRY` (default `3`) apply to every request.

## Restarts

On startup, pipelines and tasks that were running when the server stopped are set to `TASK_RESUME` when `RESUME_PIPELINES=true` (the default) and picked up again, or to `TASK_FAILED` when it is `false`.

## API-only instances

`CONSUME_PIPELINES=false` starts a server that serves the API but never takes pipelines from the queue. Running more than one consuming server against the same database is not covered by DevLake's tests: the queue relies on table locks, and the code notes that this is unverified on PostgreSQL.

## Settings

| Variable | Default | Effect |
| --- | --- | --- |
| `PIPELINE_MAX_PARALLEL` | unset = no limit (`env.example` sets `1`) | Pipelines running at once. `0` or unset = no practical limit (10,000). |
| `CONSUME_PIPELINES` | `true` | Whether this instance runs pipelines from the queue. |
| `RESUME_PIPELINES` | `true` | Resume interrupted pipelines on startup instead of failing them. |
| `API_REQUESTS_PER_HOUR` | `18000` | Fallback request budget per task. |
| `API_TIMEOUT` | `120s` | Timeout per API request. |
| `API_RETRY` | `3` | Retries per API request. |
| `SKIP_SUBTASK_PROGRESS` | `false` | Skip writing subtask progress to the database, which saves writes on large runs. |
| `DB_MAX_CONNS` | `100` | Maximum open database connections. |
| `DB_IDLE_CONNS` | `10` | Maximum idle database connections. |

See [Environment Variables](../GettingStarted/Environment.md) for all settings.
