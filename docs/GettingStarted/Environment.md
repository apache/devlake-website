---
title: "Environment Variables"
sidebar_position: 6
description: How to set up environment variables for DevLake
---

This document explains how to set environment variables for Apache DevLake and what environment variables can be set.

## Environment Variables

Variables can be set in the `.env` file read by the `devlake` container or as container environment variables. The [`env.example`](https://github.com/apache/devlake/blob/main/env.example) file in the repository lists them with comments. Defaults below are the values used when a variable is unset.

### Database

| Variable | Default | Description |
| --- | --- | --- |
| `DB_URL` | none (required) | Connection string. MySQL: `mysql://user:pass@host:3306/lake?charset=utf8mb4&parseTime=True&loc=UTC`. PostgreSQL: `postgres://user:pass@host:5432/lake?sslmode=disable` (the schemes `postgresql://` and `pg://` also work). |
| `DB_MAX_CONNS` | `100` | Maximum open connections in the pool. |
| `DB_IDLE_CONNS` | `10` | Maximum idle connections in the pool. |
| `DB_LOGGING_LEVEL` | `Error` | SQL logging: `Silent`, `Error`, `Warn` or `Info`. Queries slower than 1 second are logged at `Warn`. |
| `FORCE_MIGRATION` | `false` | When the database needs migrating after an upgrade, the server waits for confirmation (the Config UI prompt, or `GET /proceed-db-migration`). Set to `true` to migrate on startup without asking. |
| `ENCRYPTION_SECRET` | none (required; the server will not start without it) | Key used to encrypt credentials stored in the database. Keep it stable: changing it makes stored tokens unreadable. |

### Pipelines and API calls

See [How Pipelines Run](../Overview/PipelineExecution.md) for how these interact.

| Variable | Default | Description |
| --- | --- | --- |
| `PIPELINE_MAX_PARALLEL` | `1` | Pipelines that may run at the same time. `0` means no practical limit. |
| `RESUME_PIPELINES` | `true` | On startup, resume pipelines that were running when the server stopped. When `false` they are marked failed. |
| `CONSUME_PIPELINES` | `true` | When `false`, this instance serves the API but does not run pipelines. |
| `SKIP_SUBTASK_PROGRESS` | `false` | Skip writing subtask progress to the database. |
| `API_REQUESTS_PER_HOUR` | `18000` | Request budget per task when the connection sets no rate limit and the plugin cannot read one from the data source. |
| `API_TIMEOUT` | `120s` | Timeout per HTTP request to a data source (Go duration format). |
| `API_RETRY` | `3` | Retries per HTTP request. |
| `GRAPHQL_RATE_LIMIT` | unset | Fallback rate limit for GraphQL clients when the server does not report one. |

### Network and security

| Variable | Default | Description |
| --- | --- | --- |
| `IN_SECURE_SKIP_VERIFY` | `false` | Skip TLS certificate verification for data-source APIs and `gitextractor` clones. |
| `ENDPOINT_CIDR_BLACKLIST` | empty | Comma-separated CIDRs that connection endpoints must not resolve into, for example `10.0.0.0/8, 172.16.0.0/12`. |
| `FORBID_REDIRECTION` | `false` | Do not follow HTTP redirects from data-source APIs. |
| `WRAP_RESPONSE_ERROR` | `false` | Replace error details returned by "test connection" with a generic message. |
| `PUSH_API_ALLOWED_TABLES` | empty | Comma-separated tables the Push API may write to. Empty disables the Push API; `_devlake_*` tables are always refused. |
| `AUTH_ENABLED`, `OIDC_*`, `SESSION_*`, `COOKIE_*`, `FORWARDED_USER_SECRET` | auth off | Authentication and single sign-on. See the comments in `env.example`. |

### Server, logging and plugins

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `8080` | HTTP port of the API server. |
| `MODE` | `debug` (`env.example` sets `release`) | Gin mode: `debug`, `release` or `test`. |
| `LOGGING_LEVEL` | `Info` | `Debug`, `Info`, `Warn` or `Error`. |
| `LOGGING_FORMAT` | text | Set to `json` for JSON log lines. |
| `LOGGING_DIR` | `./logs` | Directory for `devlake.log` and per-pipeline log files. |
| `ENABLE_STACKTRACE` | `false` | Include stack traces in error messages. |
| `NOTIFICATION_ENDPOINT` | empty | URL that receives a POST when a pipeline starts and finishes. |
| `NOTIFICATION_SECRET` | empty | Secret mixed into the `sign` query parameter (SHA-256 of body + secret + nonce) so the receiver can verify the notification. |
| `REMOTE_PLUGIN_DIR` | `python/plugins` | Directory of Python plugins. |
| `DISABLED_REMOTE_PLUGINS` | `false` | Set to `true` to skip loading Python plugins. |

### Plugin-specific

| Variable | Default | Description |
| --- | --- | --- |
| `JIRA_JQL_AUTO_FULL_REFRESH` | `false` | See the [Jira plugin](../Plugins/jira.md#environment-variables). |
| `JIRA_SKIP_UNPARSEABLE_ISSUES` | `false` | See the [Jira plugin](../Plugins/jira.md#environment-variables). |
| `GITLAB_SERVER_COLLECT_ALL_USERS` | `true` | See the [GitLab plugin](../Plugins/gitlab.md#environment-variables). |
| `GITHUB_PR_EXCLUDELIST` | empty | Comma-separated GitHub logins (for example `dependabot[bot]`) whose PRs, reviews and comments are skipped. |
| `GITHUB_TOKEN_REFRESH_BUFFER_MINUTES` | `5` | GitHub App tokens are refreshed this many minutes before they expire. |
| `SKIP_COMMIT_STAT` | `false` | `gitextractor`: skip per-commit line statistics. |
| `SKIP_COMMIT_FILES` | `true` | `gitextractor`: skip per-file commit data. Part of commit stats, so it is skipped too when `SKIP_COMMIT_STAT` is `true`. |
| `GIT_EXTRACTOR_KEEP_REPO` | `false` | `gitextractor`: keep the cloned repository on disk after the task. |


### PLUGIN_DIR

Directory scanned at startup for shared-object plugins (`.so`). The released binary already contains every official plugin; anything found here is loaded on top of that set, which makes this the directory to use for a custom or third-party plugin.

| Environment Variable | Description                                                                            | Default Value |
| -------------------- | -------------------------------------------------------------------------------------- | ------------- |
| `PLUGIN_DIR`         | Directory scanned for sideloaded `.so` plugins. A missing directory is not an error.   | `bin/plugins` |

- In the Docker image, mount your plugins over `/app/bin/plugins`.
- A plugin that fails to load — usually a toolchain or dependency mismatch — is logged and skipped; the server keeps running without it.
- A sideloaded plugin whose name matches an official plugin overrides it, and the override is logged as a warning.

See [Sideloading plugins](../DeveloperManuals/DeveloperSetup.md#sideloading-plugins) for how to build one.

### ENABLE_SUBTASKS_BY_DEFAULT

This environment variable is used to enable or disable the execution of subtasks.

#### How to set

The format is as follows: plugin_name1:subtask_name1:enabled_value,plugin_name2:subtask_name2:enabled_value,plugin_name3:subtask_name3:enabled_value

Guidance on locating the [plugin_name and subtask_name](https://github.com/apache/devlake/blob/release-v1.0/backend/plugins/jira/tasks/issue_changelog_collector.go#L41):

- plugin_name: Represents the plugin's name, such as 'jira' for the Jira plugin.
- subtask_name: Denotes the subtask's name, like 'collectIssueChangelogs' for the Jira plugin."

Example 1: Enable some subtasks that are closed by default

```shell
ENABLE_SUBTASKS_BY_DEFAULT="jira:collectIssueChangelogs:true,jira:extractIssueChangelogs:true,jira:convertIssueChangelogs:true,tapd:collectBugChangelogs:true,tapd:extractBugChangelogs:true,tapd:convertBugChangelogs:true,zentao:collectBugRepoCommits:true,zentao:extractBugRepoCommits:true,zentao:convertBugRepoCommits:true,zentao:collectStoryRepoCommits:true,zentao:extractStoryRepoCommits:true,zentao:convertStoryRepoCommits:true,zentao:collectTaskRepoCommits:true,zentao:extractTaskRepoCommits:true,zentao:convertTaskRepoCommits:true"
```

Example 2: Close some subtasks that are executed by default

```shell
ENABLE_SUBTASKS_BY_DEFAULT="github_graphql:Collect Job Runs:false,github_graphql:Extract Job Runs:false,github_graphql:Convert Job Runs:false"
```

### GITHUB_GRAPHQL_JOB\_...

This set of environment variables is used to configure and finetune the behavior of the GitHub GraphQL Job Runs collection process.

| Environment Variable                    | Description                                                                           | Default Value |
| --------------------------------------- | ------------------------------------------------------------------------------------- | ------------- |
| GITHUB_GRAPHQL_JOB_COLLECTION_MODE      | Specifies the mode of job collection. Possible values are `BATCHING` and `PAGINATING` | `BATCHING`    |
| GITHUB_GRAPHQL_JOB_BATCHING_INPUT_STEP  | Defines the step size for batching mode.                                              | `10`          |
| GITHUB_GRAPHQL_JOB_BATCHING_PAGE_SIZE   | Defines the limit of jobs to collect in a batch for each run.                         | `20`          |
| GITHUB_GRAPHQL_JOB_PAGINATING_PAGE_SIZE | Defines the page size for paginating mode.                                            | `50`          |

#### When to Use

These environment variables are particularly useful when dealing with large repositories that have a significant number of job runs. By adjusting these settings, you can optimize the data collection process to better suit your specific needs and infrastructure capabilities. Also this can help to avoid timeouts on the github GraphQL API with too large requests.

- Use `BATCHING` for `GITHUB_GRAPHQL_JOB_COLLECTION_MODE` when your workflow runs typically have less than 20 jobs and you want to minimize the number of API calls to GitHub.
  - Adjust `GITHUB_GRAPHQL_JOB_BATCHING_INPUT_STEP` and `GITHUB_GRAPHQL_JOB_BATCHING_PAGE_SIZE` to control how many jobs are collected in each batch. **NOTE:** Increasing these values can lead to timeouts if the requests become too large.
- Use `PAGINATING` for `GITHUB_GRAPHQL_JOB_COLLECTION_MODE` when your workflow runs have a large number of jobs (e.g., more than 50). This mode will only query 1 Workflow run at a time and paginate through the jobs, reducing the risk of timeouts.
  - Adjust `GITHUB_GRAPHQL_JOB_PAGINATING_PAGE_SIZE` to control how many jobs are fetched per page. A smaller page size can help avoid timeouts but may increase the total number of API calls.

TLDR: `BATCHING` is more efficient for smaller workflows, while `PAGINATING` will guarantee complete collection of jobs for larger workflows.

## How to take effect

After setting the environment variable, restart the DevLake service to take effect.

- For Docker Compose, run `docker-compose down` and `docker-compose up -d`.
- For Helm, run `helm upgrade devlake devlake/devlake --recreate-pods`.
