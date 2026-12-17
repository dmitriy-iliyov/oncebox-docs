---
id: persistence
title: "Outbox Tables on PostgreSQL, MySQL and Oracle"
sidebar_label: "Persistence"
description: "Databases supported by oncebox, dialect modules, the outbox, DLQ, inbox and jobs table schemas, the JdbcTemplate it uses and the MySQL isolation level."
sidebar_position: 8
---

# Persistence

## Databases

| Database   | Minimum version | Module               | UUID column | Time column                |
|------------|-----------------|----------------------|-------------|----------------------------|
| PostgreSQL | 16              | `oncebox-postgresql` | `UUID`      | `TIMESTAMPTZ`              |
| MySQL      | 8.0.13          | `oncebox-mysql`      | `BINARY(16)`| `DATETIME(6)`, UTC         |
| Oracle     | 23              | `oncebox-oracle`     | `RAW(16)`   | `TIMESTAMP WITH TIME ZONE` |

Add exactly one dialect module. The starter declares all three as optional, so none is on your classpath by default,
and the matching one is selected from the JDBC URL in `spring.datasource.url` (or `spring.datasource.hikari.jdbc-url`).

:::caution The JDBC URL property must be set
The dialect is chosen from the property, not from the `DataSource` bean. A `DataSource` declared in code without
`spring.datasource.url`, or one supplied by Testcontainers `@ServiceConnection`, selects no dialect, and the context
fails on a missing `OnceboxRepositoryFactory` bean. Set `spring.datasource.url` as well (for tests, through
`@DynamicPropertySource`). Only `jdbc:postgresql:`, `jdbc:mysql:` and `jdbc:oracle:` URLs are supported; an H2 or
`jdbc:mariadb:` URL fails the context with `Unsupported database`.
:::

Repositories use Spring's `JdbcTemplate` directly; no JPA or Hibernate is involved, and the outbox works the same
whether your application uses JPA, jOOQ or plain JDBC - as long as they share the transaction manager and
`DataSource`.

## JdbcTemplate

oncebox works through its own template, the bean `onceboxJdbcTemplate`, built from the application's `DataSource`.
It is declared with `defaultCandidate = false`:

- application code that injects a `JdbcTemplate` by type gets Spring Boot's `jdbcTemplate`, and the
  `spring.jdbc.template.*` settings apply to it as usual;
- those settings (`max-rows`, `query-timeout`, `fetch-size`) do not reach oncebox queries;
- oncebox beans get their template by name.

To tune the template oncebox uses, declare your own bean under the same name, also not a default candidate, in any
configuration class of the application:

```java
@Configuration
class OnceboxJdbcConfiguration {

    @Bean(defaultCandidate = false)
    JdbcTemplate onceboxJdbcTemplate(DataSource dataSource) {
        JdbcTemplate template = new JdbcTemplate(dataSource);
        template.setQueryTimeout(30);
        return template;
    }
}
```

:::warning
Build it from the `DataSource` your transaction manager uses. A template on another `DataSource` writes events
outside the business transaction, and the outbox loses its atomicity without an error.
:::

Leave out `defaultCandidate = false` and your bean becomes an ordinary candidate: Spring Boot then backs off from its
own `jdbcTemplate`, and every `JdbcTemplate` injected by type in the application is the oncebox one again.

## Tables

| Table               | Needed when                         | Contents                                         |
|---------------------|-------------------------------------|--------------------------------------------------|
| `outbox_events`     | the outbox is enabled               | Events waiting for, in, or after delivery        |
| `oncebox_jobs`      | any cleanup is enabled (outbox, DLQ or inbox) | Distributed locks of the cleanup jobs  |
| `outbox_dlq_events` | the outbox and its DLQ are enabled  | Events that exhausted their retries              |
| `inbox_events`      | the inbox is enabled                | Ids of consumed events                           |

How the tables get created is set by `oncebox.schema.mode`: oncebox applies its migrations with Flyway, with
Liquibase or straight through JDBC, or leaves the schema to you, which is the default. See
[Schema Migrations](schema.md). The DDL below is the PostgreSQL version; the migrations for every dialect are in
[`oncebox-starter/src/main/resources/db/oncebox`](https://github.com/dmitriy-iliyov/oncebox/tree/main/oncebox-starter/src/main/resources/db/oncebox).

### outbox_events

PostgreSQL:

```sql
CREATE TABLE IF NOT EXISTS outbox_events (
    id            UUID PRIMARY KEY,
    status        VARCHAR(50)  NOT NULL,
    event_type    VARCHAR(255) NOT NULL,
    payload_type  VARCHAR(255) NOT NULL,
    payload       TEXT         NOT NULL,
    retry_count   INTEGER      NOT NULL,
    next_retry_at TIMESTAMPTZ  NOT NULL DEFAULT clock_timestamp(),
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT clock_timestamp(),
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT clock_timestamp(),
    lock_token    UUID
);

CREATE INDEX IF NOT EXISTS idx_outbox_by_event_type_and_next_retry_at
    ON outbox_events(event_type, next_retry_at)
    WHERE status = 'PENDING';

CREATE INDEX IF NOT EXISTS idx_outbox_by_status_and_updated_at
    ON outbox_events(status, updated_at)
    WHERE status IN ('IN_PROCESS', 'FAILED', 'PROCESSED');
```

| Column          | Meaning                                                                   |
|-----------------|---------------------------------------------------------------------------|
| `id`            | UUIDv7 event id, sent as `oncebox_event_id`                                |
| `status`        | `PENDING`, `IN_PROCESS`, `PROCESSED`, `FAILED`                             |
| `event_type`    | Event type from `oncebox.outbox.events`                                    |
| `payload_type`  | Class name of the payload                                                  |
| `payload`       | Serialized payload, JSON by default                                        |
| `retry_count`   | Failed attempts so far                                                     |
| `next_retry_at` | When the event is due; set on insert and after each failure                |
| `created_at`    | When the event was stored                                                  |
| `updated_at`    | Last status change; the age used by stuck recovery and cleanup             |
| `lock_token`    | Token of the capture that holds the event, see [fencing](core.mdx#fencing-with-a-lock-token) |

### outbox_dlq_events

PostgreSQL:

```sql
CREATE TABLE IF NOT EXISTS outbox_dlq_events (
    id            UUID PRIMARY KEY,
    status        VARCHAR(50)  NOT NULL,
    dlq_status    VARCHAR(50)  NOT NULL,
    event_type    VARCHAR(255) NOT NULL,
    payload_type  VARCHAR(255) NOT NULL,
    payload       TEXT         NOT NULL,
    retry_count   INTEGER      NOT NULL,
    next_retry_at TIMESTAMPTZ  NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL,
    updated_at    TIMESTAMPTZ  NOT NULL,
    moved_at      TIMESTAMPTZ  NOT NULL DEFAULT clock_timestamp()
);

CREATE INDEX IF NOT EXISTS idx_outbox_dlq_by_moved_at
    ON outbox_dlq_events(moved_at)
    WHERE dlq_status = 'TO_RETRY';
```

| Column          | Meaning                                                   |
|-----------------|-----------------------------------------------------------|
| `id`            | The event id, the same as in `outbox_events`              |
| `status`        | The outbox status the event was moved with, `FAILED`      |
| `dlq_status`    | `MOVED`, `IN_PROCESS`, `TO_RETRY`, `RESOLVED`             |
| `event_type`    | Event type from `oncebox.outbox.events`                   |
| `payload_type`  | Class name of the payload                                 |
| `payload`       | Serialized payload, JSON by default                       |
| `retry_count`   | Failed attempts before the event was moved                |
| `next_retry_at` | Copied from `outbox_events`                               |
| `created_at`    | When the event was first stored in `outbox_events`        |
| `updated_at`    | Last status change in the DLQ; the age used by cleanup    |
| `moved_at`      | When the event entered the DLQ; the order of the DLQ      |

### inbox_events

```sql
CREATE TABLE IF NOT EXISTS inbox_events (
    id          UUID PRIMARY KEY,
    consumed_at TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()
);

CREATE INDEX IF NOT EXISTS idx_inbox_by_consumed_at ON inbox_events(consumed_at);
```

| Column        | Meaning                                                    |
|---------------|------------------------------------------------------------|
| `id`          | Id of a consumed event, read from `oncebox_event_id`       |
| `consumed_at` | When the event was consumed; the age used by cleanup       |

The primary key on `id` is what makes deduplication safe under concurrency: two instances that receive the same event
at once cannot both insert it.

### oncebox_jobs

```sql
CREATE TABLE IF NOT EXISTS oncebox_jobs (
    job_name          VARCHAR(255) PRIMARY KEY,
    lock_until        TIMESTAMPTZ NOT NULL,
    locked_by         UUID,
    locked_at         TIMESTAMPTZ NOT NULL,
    lock_at_least_for BIGINT      NOT NULL,
    lock_at_most_for  BIGINT      NOT NULL
);
```

One row per cleanup job: `outbox-processed-cleanup`, `outbox-dlq-cleanup` and `inbox-cleanup`. A row is inserted when
the job is enabled, with a lock that has already expired. On every start the existing row gets the current
`lock_at_least_for` and `lock_at_most_for`; its lock is left as it is, so a starting instance does not release a lock
that another instance holds.

| Column              | Meaning                                                                                  |
|---------------------|------------------------------------------------------------------------------------------|
| `job_name`          | Name of the cleanup job                                                                  |
| `lock_until`        | Until when the lock is held; an instance takes the lock only once this moment has passed |
| `locked_by`         | Id of the instance that took the lock last; `NULL` until the job first runs              |
| `locked_at`         | When the lock was taken last                                                             |
| `lock_at_least_for` | Milliseconds the lock is held at least, even when the job finishes earlier               |
| `lock_at_most_for`  | Milliseconds after which a lock its holder did not release expires                       |

Taking the lock sets `lock_until` to `lock_at_most_for` from now. Releasing it sets `lock_until` to the later of now and
`locked_at` plus `lock_at_least_for`, so a job that finishes quickly is not started again by another instance right
away. See [distributed lock](polling.md#distributed-lock) for the settings.

## Time

All timestamps are written and compared by the database, see [Core Concepts](core.mdx#the-database-clock). MySQL
stores UTC wall time in `DATETIME(6)` columns and needs 8.0.13+ for expression defaults.

## MySQL isolation level

:::important Run the outbox at READ COMMITTED on MySQL
Under InnoDB's default `REPEATABLE READ`, the `SELECT ... FOR UPDATE SKIP LOCKED` polling query takes next-key (gap)
locks, and several instances polling the same table deadlock instead of each taking a disjoint batch.
`READ COMMITTED` disables gap locking. The outbox never needs repeatable reads, so this is safe.
:::

```yaml
spring:
  datasource:
    hikari:
      transaction-isolation: TRANSACTION_READ_COMMITTED
```

PostgreSQL and Oracle are not affected.

## Oracle batch sizes

Oracle releases before 23ai reject an `IN` list of more than 1000 elements (`ORA-01795`), and oncebox passes a batch
to the database as a single `IN` list. On Oracle the starter probes the database once at startup; if it has that
limit, every effective batch size above 1000 fails the context - events, stuck recovery, the cleanups and the DLQ
transfers, including the values they inherit from defaults. Lower them to 1000 or less, see
[Troubleshooting](../troubleshooting.md#a-batch-size-above-1000-on-oracle).

The batch `consume` of the inbox splits its lookup into chunks of 1000 by itself, since its size comes from the
listener, not from oncebox.

## Table growth

`outbox_events` holds processed events until cleanup removes them (`oncebox.outbox.clean-up.ttl`, default `24h`), and
`inbox_events` holds ids for `oncebox.inbox.clean-up.ttl`. Size the TTLs to your write rate: a high-volume service
with a long TTL keeps millions of rows, and every capture and cleanup query pays for them.
