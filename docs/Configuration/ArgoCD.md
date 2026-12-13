---
title: "Argo CD"
description: Configure the Argo CD plugin
---

## Add a connection

In Config UI, add an Argo CD connection with a name, the server API endpoint (for example, `https://argocd.example.com/api/v1`), and a bearer token. See the [Argo CD token command](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_account_generate-token/) for token generation. The default rate limit is 3,000 requests per hour; adjust it if needed. Test and save the connection.

## Select applications

Add data scopes by choosing projects and applications. Add the connection and its selected applications to a DevLake project, set the sync policy, and start data collection.

## Configure deployments

In the scope configuration, regular expressions control how sync operations become deployments:

- **Environment Detection** identifies production deployments. The default pattern is `(?i)prod(.*)`.
- **Deployment Pattern** optionally filters operations by application name. Leave it empty to include all applications.
- **Production Pattern** is an optional additional pattern for production detection.

Argo CD limits application revision history to 10 entries by default. To retain more history, adjust `revisionHistoryLimit` in the Argo CD application settings.
