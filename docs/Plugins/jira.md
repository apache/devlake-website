---
title: "Jira"
description: >
  Jira Plugin
---

## Summary

This plugin collects Jira data through Jira REST API. It then computes and visualizes various engineering metrics from the Jira data.

## Supported Versions
Available for Jira Cloud, Sever/Data Center 7.x, 8.x. Check [this doc](https://devlake.apache.org/docs/Overview/SupportedDataSources#data-sources-and-data-plugins) for more details.

## Entities

Check out the [Jira entities](/Overview/SupportedDataSources.md#data-collection-scope-by-each-plugin) collected by this plugin.

### How to get more entities
Environment Variables `ENABLE_SUBTASKS_BY_DEFAULT` can be set to enable or disable the execution of subtasks, so that more entities can be collected.
Check [this doc](/GettingStarted/Environment.md#enable_subtasks_by_default) for more details.

## Data Refresh Policy

Check out the [data refresh policy](/Overview/SupportedDataSources.md#jira) of this plugin.

## Metrics

Metrics that can be calculated based on the data collected from Jira:

- [Requirement Count](/Metrics/RequirementCount.md)
- [Requirement Lead Time](/Metrics/RequirementLeadTime.md)
- [Requirement Delivery Rate](/Metrics/RequirementDeliveryRate.md)
- [Requirement Granularity](/Metrics/RequirementGranularity.md)
- [Bug Age](/Metrics/BugAge.md)
- [Bug Count per 1k Lines of Code](/Metrics/BugCountPer1kLinesOfCode.md)
- [Incident Age](/Metrics/IncidentAge.md)
- [Incident Count per 1k Lines of Code](/Metrics/IncidentCountPer1kLinesOfCode.md)

## Configuration

- Configuring Jira via [config-ui](/Configuration/Jira.md).
- Configuring Jira via Config UI's [advanced mode](/Configuration/AdvancedMode.md#4-jira).

## API Sample Request

You can trigger data collection by making a POST request to `/pipelines`. The board must already be added as a scope of the connection (`PUT /plugins/jira/connections/{connectionId}/scopes`).

The usual way is to reference a scope config by id. If the board already has a scope config attached, you can omit `scopeConfigId` and that one is used:

```shell
curl 'http://localhost:8080/pipelines' \
--header 'Content-Type: application/json' \
--data-raw '
{
  "name": "MY PIPELINE",
  "plan": [
    [
      {
        "plugin": "jira",
        "options": {
          "connectionId": 1,
          "boardId": 8,
          "scopeConfigId": 1
        }
      }
    ]
  ]
}
'
```

To pass the settings inline instead, use `scopeConfig`. It takes the same fields as a scope config created via `POST /plugins/jira/connections/{connectionId}/scope-configs`:

```json
"options": {
  "connectionId": 1,
  "boardId": 8,
  "scopeConfig": {
    "epicKeyField": "customfield_10014",
    "storyPointField": "customfield_10016",
    "dueDateField": "duedate",
    "extraJql": "",
    "applicationType": "",
    "remotelinkCommitShaPattern": "",
    "remotelinkRepoPattern": [
      { "pattern": "", "regex": "" }
    ],
    "typeMappings": {
      "10040": {
        "standardType": "INCIDENT",
        "statusMappings": {
          "Resolved": { "standardStatus": "DONE" }
        }
      }
    }
  }
}
```

:::caution
Older versions passed these settings as `transformationRules`. That key is no longer read, and unknown keys are ignored without an error, so a pipeline using it runs with an empty configuration.
:::

## Environment variables

| Variable | Default | Effect |
| --- | --- | --- |
| `JIRA_JQL_AUTO_FULL_REFRESH` | `false` | When a board's filter JQL changes, collection fails with "filter jql has changed, please use fullSync mode". Set to `true` to switch to a full sync automatically instead. |
| `JIRA_SKIP_UNPARSEABLE_ISSUES` | `false` | When a page of issues returns a successful status but a body that is not valid JSON (a truncated payload, or an HTML page from a proxy), the issue collector fails. Set to `true` to log and skip that page instead. HTTP error statuses are retried as usual. |
