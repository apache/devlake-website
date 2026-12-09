---
title: "Use PostgreSQL"
description: >
  Run DevLake and its Grafana dashboards on PostgreSQL instead of MySQL
sidebar_position: 7
---

DevLake supports MySQL and PostgreSQL as its database. The release `docker-compose.yml` and the Helm chart default to MySQL; this page lists what to change for PostgreSQL.

## DevLake server

Point `DB_URL` at PostgreSQL. The scheme selects the driver: `postgres://`, `postgresql://` and `pg://` all select PostgreSQL.

```shell
DB_URL=postgres://merico:merico@postgres:5432/lake?sslmode=disable
```

Use `sslmode=require` (or `verify-ca` / `verify-full`) for a database that requires TLS. Everything else, including `DB_MAX_CONNS` and `DB_IDLE_CONNS`, works as described in [Environment Variables](./Environment.md#database).

## Grafana dashboards

The `devlake-dashboard` image ships one set of dashboards per database, in `/etc/grafana/dashboards/mysql` and `/etc/grafana/dashboards/postgresql`. On startup it deletes the set it does not need and creates the datasource. Select PostgreSQL with these variables on the dashboard container. The `DATABASE_*` defaults apply only when `DATABASE_TYPE` is set:

| Variable | Default | Description |
| --- | --- | --- |
| `DATABASE_TYPE` | (auto-detect) | `postgresql` or `mysql`. If unset, the image uses PostgreSQL when `POSTGRES_URL` is set, else MySQL. |
| `DATABASE_HOST` | `postgres` | Database host. |
| `DATABASE_PORT` | `5432` | Database port. |
| `DATABASE_NAME` | `lake` | Database name. |
| `DATABASE_USER` | `merico` | User Grafana connects as. Dashboards only read, so a read-only user works. |
| `DATABASE_PASSWORD` | `merico` | Password for that user. |
| `DATABASE_SSL_MODE` | `disable` | `disable`, `require`, `verify-ca` or `verify-full`. |
| `DATABASE_SSL_ROOT_CERT` | unset | Path inside the container to a CA certificate, for `verify-ca` / `verify-full` against a private CA. |
| `DATABASE_SSL_CERT`, `DATABASE_SSL_KEY` | unset | Paths to a client certificate and key, for client-certificate authentication. |

`POSTGRES_URL` (`host:port`), `POSTGRES_DATABASE`, `POSTGRES_USER` and `POSTGRES_PASSWORD` are still read by older images and when `DATABASE_TYPE` is unset.

:::caution
A few dashboards are currently shipped for MySQL only (Claude Code adoption, incident.io, Linear and Rootly). On PostgreSQL they load but their panels fail.
:::

## Docker Compose example

The repository's [`docker-compose-dev-postgresql.yml`](https://github.com/apache/devlake/blob/main/docker-compose-dev-postgresql.yml) runs the full stack on PostgreSQL and can serve as a template. The relevant parts:

```yaml
services:
  postgres:
    image: postgres:18
    environment:
      POSTGRES_DB: lake
      POSTGRES_USER: merico
      POSTGRES_PASSWORD: merico
  grafana:
    image: devlake.docker.scarf.sh/apache/devlake-dashboard:latest
    environment:
      DATABASE_TYPE: postgresql
      DATABASE_HOST: postgres
      DATABASE_PORT: 5432
      DATABASE_NAME: lake
      DATABASE_USER: merico
      DATABASE_PASSWORD: merico
  devlake:
    environment:
      DB_URL: postgres://merico:merico@postgres:5432/lake?sslmode=disable
```

## Switching an existing installation

DevLake does not ship a tool to move data from MySQL to PostgreSQL. The simplest route is a fresh PostgreSQL database, recreate the connections and projects, and collect the data again.
