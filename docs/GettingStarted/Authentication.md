---
title: "Security and Authentication"
sidebar_position: 5
description: How to secure your deployment and enable the Authentication
---

The document explains how you can set up Apache DevLake securely. 

First of all, there are 4 services included in the deployment:

- database: `mysql` is supported, you may use it or any other compatible DBS like cloud-based systems. You should follow the document from the database to make it secure.
- grafana: You are likely to use it most of the time, browsing built-in dashboards, and creating your own customized metric. grafana supports [User Management](https://grafana.com/docs/grafana/latest/administration/user-management/), please follow the official document to set it up based on your need.
- devlake: This is the core service for Data Collection and Metric Calculation, all collected/calculated data would be stored to the database, and accessed by the `grafana` service. By default `devlake` does not authenticate requests, so we don't recommend that you expose its port to the outside world. It can authenticate requests itself when `AUTH_ENABLED=true`; see [Built-in authentication](#built-in-authentication).
- config-ui: A web interface to set up `devlake` to do the work. You may set up an automated `blueprint` to collect data. `config-ui` supports `Basic Authentication`, by simply set up the Environment Variable `ADMIN_USER` and `ADMIN_PASS` for the container. There are commented lines in `config-ui.environment` section in our `docker-compose.yml` file for your convenience.
In General, we suggest that you reduce the Attack Surface as small as possible.


### Internal Deployment (Recommended)

- database: Remove the `ports` if you don't need to access the database directly
- devlake: Remove the `ports` section. If you want to call the API directly, do it via `config-ui/api` endpoint.
- grafana: We have no choice but to expose the `ports` for people to browse the dashboards. However, you may want to set up the User Management, and a read-only database account for `grafana`
- config-ui: Normally, exposing the `ports` with `Basic Authentication` is sufficient for Internal Deployment, you may choose to remove the `ports` and use techniques like `k8s port-forwarding` or `expose-port-when-needed` to enhance the security. Keep in mind config-ui is NOT designed to be used by many people, and it shouldn't be. Do NOT grant access if NOT necessary.


### Internet Deployment (NOT Recommended)

THIS IS DANGEROUS, DON'T DO IT. If you insist, here are some suggestions you may follow, please consult Security Advisor before everything:

- database: Same as above.
- grafana: Same as above. In addition, set up the `HTTPS` for the transportation.
- devlake: Same as above.
- config-ui: Same as above. In addition, use port-forward if you are using `k8s`, otherwise, set up `HTTPS` for the transportation.


## Built-in authentication

The `devlake` server can authenticate requests itself instead of relying only on `config-ui`'s Basic Authentication. This is off by default. Independently of it, the `/rest/...` and `/push/...` paths always require an API key.

With `AUTH_ENABLED=true`, every request except `/ping`, `/ready`, `/health`, `/version`, `/proceed-db-migration`, `/swagger/*` and the `/auth/*` login endpoints needs one of:

| Method | How it is presented | Notes |
| --- | --- | --- |
| API key | `Authorization: Bearer <key>` on `/rest/...` paths (and `/push/...`) | Create keys in Config UI, see [API Keys](../Configuration/APIKeys.md). A key only works for paths matching its *allowed path* regex, and stops working after its expiry. |
| OIDC session | Session cookie set after signing in through an identity provider | Needs `OIDC_ENABLED=true`. Unsafe methods (POST, PATCH, PUT, DELETE) also need the CSRF header that Config UI sends. |
| Trusted proxy header | `X-Forwarded-User` (and optionally `X-Forwarded-Email`) plus `X-Forwarded-User-Secret` | For an authenticating proxy such as oauth2-proxy. The headers are ignored unless `X-Forwarded-User-Secret` matches `FORWARDED_USER_SECRET`. |

When `AUTH_ENABLED` is not `true`, a `Basic` header that `config-ui` has already checked against `ADMIN_USER`/`ADMIN_PASS` is accepted as the user name. With `AUTH_ENABLED=true` that header is no longer trusted, because `devlake` never checks the password.

### Variables

| Variable | Default | Description |
| --- | --- | --- |
| `AUTH_ENABLED` | `false` | Master switch for the checks above. |
| `FORWARDED_USER_SECRET` | empty | Shared secret the proxy sends as `X-Forwarded-User-Secret`. Empty means forwarded user headers are never trusted. |
| `OIDC_ENABLED` | `false` | Enable sign-in through OIDC identity providers. Requires `AUTH_ENABLED=true`. |
| `OIDC_PROVIDERS` | empty | Comma-separated provider names, for example `entra,google`. Required when `OIDC_ENABLED=true`. |
| `OIDC_<NAME>_ISSUER_URL` | | Required. Issuer URL of provider `<NAME>`. |
| `OIDC_<NAME>_CLIENT_ID` | | Required. |
| `OIDC_<NAME>_CLIENT_SECRET` | | Required unless `OIDC_<NAME>_USE_WORKLOAD_IDENTITY=true` (Microsoft Entra with Azure Workload Identity). |
| `OIDC_<NAME>_REDIRECT_URL` | | Required. Must match the redirect URI registered with the provider; the path is `/api/auth/callback` behind Config UI. |
| `OIDC_<NAME>_SCOPES` | `openid,profile,email` | Comma-separated; keep `openid`. |
| `OIDC_<NAME>_DISPLAY_NAME` | provider name | Label of the login button. |
| `OIDC_<NAME>_POST_LOGOUT_REDIRECT_URL` | | Where the provider sends the user after logout. Must be an absolute http(s) URL. |
| `OIDC_LOGOUT_REDIRECT` | `false` | Also sign the user out at the provider on logout. |
| `OIDC_ALLOW_EMAILS`, `OIDC_ALLOW_DOMAINS` | empty | Comma-separated allow lists for signed-in users (case-insensitive). |
| `OIDC_ACCESS_REQUEST_URL` | empty | Absolute http(s) URL shown as "Request access" to users who are not allowed. |
| `SESSION_SECRET` | empty | Required with OIDC; at least 32 bytes. Signs session tokens. Changing it signs everyone out. |
| `SESSION_TTL` | `8h` | Session lifetime (Go duration). |
| `COOKIE_SECURE` | `true` | Set to `false` only for local HTTP development. |
| `COOKIE_DOMAIN` | empty | Set when API and UI are served from different subdomains of one parent domain. |

The server refuses to start when these are inconsistent, for example `OIDC_ENABLED=true` without `SESSION_SECRET` or without `OIDC_PROVIDERS`, or a provider missing a required variable. The commented `env.example` in the repository has a worked Entra ID and Google example.

## Disclaimer

Security is complicated, all suggestions listed above are based on what we learned so far. Apache Devlake makes no guarantee of any kind, please consult your Security Advisor before applying.


## Troubleshooting

If you run into any problem, please check the [Troubleshooting](/Troubleshooting/Installation.md) or [create an issue](https://github.com/apache/devlake/issues)
