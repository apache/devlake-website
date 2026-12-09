---
title: "GitLab"
description: >
  GitLab Plugin
---

## Summary

This plugin collects GitLab data through [API](https://docs.gitlab.com/ee/api/). It then computes and visualizes various DevOps metrics from the GitLab data, which helps tech leads, QA and DevOps engineers, and project managers to answer questions such as:

- How long does it take for your codes to get merged?
- How much time is spent on code review?

## Supported Versions

Available for GitLab Cloud, Community Edition 11+. Check [this doc](https://devlake.apache.org/docs/Overview/SupportedDataSources#data-sources-and-data-plugins) for more details.

## Entities

Check out the [GitLab entities](/Overview/SupportedDataSources.md#data-collection-scope-by-each-plugin) collected by this plugin.

## Data Refresh Policy

Check out the [data refresh policy](/Overview/SupportedDataSources.md#gitlab) of this plugin.

## Metrics

Metrics that can be calculated based on the data collected from GitLab:

- [Commit Count](/Metrics/CommitCount.md)
- [Commit Author Count](/Metrics/CommitAuthorCount.md)
- [Added Lines of Code](/Metrics/AddedLinesOfCode.md)
- [Deleted Lines of Code](/Metrics/DeletedLinesOfCode.md)
- [PR Count](/Metrics/PRCount.md)
- [PR Cycle Time](/Metrics/PRCycleTime.md)
- [PR Coding Time](/Metrics/PRCodingTime.md)
- [PR Pickup Time](/Metrics/PRPickupTime.md)
- [PR Review Time](/Metrics/PRReviewTime.md)
- [PR Deploy Time](/Metrics/PRDeployTime.md)
- [PR Time To Merge](/Metrics/PRTimeToMerge.md)
- [PR Merge Rate](/Metrics/PRMergeRate.md)
- [PR Review Depth](/Metrics/PRReviewDepth.md)
- [PR Size](/Metrics/PRSize.md)
- [Build Count](/Metrics/BuildCount.md)
- [Build Duration](/Metrics/BuildDuration.md)
- [Build Success Rate](/Metrics/BuildSuccessRate.md)
- [DORA - Deployment Frequency](/Metrics/DeploymentFrequency.md)
- [DORA - Lead Time for Changes](/Metrics/LeadTimeForChanges.md)
- [DORA - Median Time to Restore Service](/Metrics/MTTR.md)
- [DORA - Change Failure Rate](/Metrics/CFR.md)

## Configuration

- Configuring GitLab via [config-ui](/Configuration/GitLab.md).
- Configuring GitLab via Config UI's [advanced mode](/Configuration/AdvancedMode.md#2-gitlab).

## API Sample Request

You can trigger data collection by making a POST request to `/pipelines`. The project must already be added as a scope of the connection (`PUT /plugins/gitlab/connections/{connectionId}/scopes`).

The usual way is to reference a scope config by id. If the project already has a scope config attached, you can omit `scopeConfigId` and that one is used:

```
curl 'http://localhost:8080/pipelines' \
--header 'Content-Type: application/json' \
--data-raw '
{
  "name": "project1-BLUEPRINT",
  "plan": [
    [
      {
        "plugin": "gitlab",
        "options": {
          "connectionId": 1,
          "projectId": 33728042,
          "scopeConfigId": 1
        }
      }
    ]
  ]
}
'
```

To pass the settings inline instead, use `scopeConfig`. It takes the same fields as a scope config created via `POST /plugins/gitlab/connections/{connectionId}/scope-configs`:

```json
"options": {
  "connectionId": 1,
  "projectId": 33728042,
  "scopeConfig": {
    "deploymentPattern": "(deploy|push-image)",
    "productionPattern": "prod",
    "envNamePattern": "(?i)prod(.*)",
    "issueComponent": "",
    "issuePriority": "(high|medium|low)$",
    "issueSeverity": "",
    "issueTypeBug": "(bug)$",
    "issueTypeIncident": "",
    "issueTypeRequirement": "(feature|feature-request)$",
    "prBodyClosePattern": "",
    "prComponent": "",
    "prType": "",
    "prSizeExcludedFileExtensions": [".lock", ".svg"],
    "refdiff": null
  }
}
```

:::caution
Older versions passed these settings as `transformationRules`. That key is no longer read, and unknown keys are ignored without an error, so a pipeline using it runs with an empty configuration.
:::

## Environment variables

| Variable | Default | Effect |
| --- | --- | --- |
| `GITLAB_SERVER_COLLECT_ALL_USERS` | `true` | On a self-hosted GitLab (any endpoint other than gitlab.com or jihulab.com), collect accounts from the instance-wide `/users` endpoint instead of each project's members. The full user list is fetched once per project in the pipeline, so on instances with many projects this adds one complete user listing per project. Set to `false` to collect only each project's members. |

## References

- [references](/DeveloperManuals/DeveloperSetup.md#references)
