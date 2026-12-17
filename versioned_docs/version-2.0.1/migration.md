---
id: migration
title: "Migrating from oncebox 2.0.0 to 2.0.1"
sidebar_label: "Migration Guide"
description: "Upgrading oncebox from 2.0.0 to 2.0.1: schema.mode replaces tables.auto-create, @EnableOncebox is gone, settings rejected at startup, Kafka template checks and API changes."
---

# Migrating from 2.0.0 to 2.0.1

2.0.1 keeps the tables of 2.0.0, but it changes a few things you have to act on:

- **the tables are no longer created by default** - `oncebox.tables.auto-create` is replaced by
  `oncebox.schema.mode`, whose default is `none`;
- `@EnableOncebox` is removed;
- several settings that 2.0.0 accepted silently now fail at startup;
- the default thread pool size and the RabbitMQ routing behaviour have changed;
- a few internal Java types were moved or changed.

Read [Removed and replaced](#removed-and-replaced) and [Startup checks](#startup-checks) before you upgrade. Every
error named there says which property to fix.

## Upgrade

Change the version of every oncebox module to `2.0.1`:

```xml
<dependency>
    <groupId>io.github.dmitriy-iliyov</groupId>
    <artifactId>oncebox-starter</artifactId>
    <version>2.0.1</version>
</dependency>
```

The tables of 2.0.0 are used as they are; how they are created has changed, see below.

## Removed and replaced

### `tables.auto-create` becomes `schema.mode`

In 2.0.0 the starter created its tables at startup by default (`oncebox.tables.auto-create: true`). In 2.0.1 that
property is gone, and `oncebox.schema.mode` decides how the tables are created. Its default is `none`: nothing is
created, and the context starts with only a warning. A service that relied on the old default starts without
complaint after the upgrade, and the first publish or consume then fails on a missing table if the database is new.

Set the mode explicitly:

```yaml
oncebox:
  schema:
    mode: flyway        # or liquibase; dev for local runs and tests; none if you create the tables yourself
```

| 2.0.0                                   | 2.0.1                                                                  |
|-----------------------------------------|------------------------------------------------------------------------|
| `tables.auto-create` absent or `true`   | `schema.mode: flyway` or `liquibase` in production, `dev` locally      |
| `tables.auto-create: false`             | `schema.mode: none`, or leave it out                                   |

The tables created by 2.0.0 are taken over as they are: Flyway records a baseline and applies the `V1` scripts, which
create only what is missing. `flyway` and `liquibase` need extra modules, and adding `flyway-core` or `liquibase-core`
also switches on Spring Boot's own Flyway or Liquibase. See [Schema Migrations](reference/schema.md) before you
choose.

### `@EnableOncebox` is removed

The starter registers itself as a Spring Boot auto-configuration. Remove `@EnableOncebox` from the application
class; the import no longer compiles.

### springdoc is optional in `oncebox-dlq-api`

`oncebox-dlq-api` no longer brings springdoc into the application. If you relied on it for Swagger UI, add
`springdoc-openapi-starter-webmvc-ui` yourself, see [REST API](reference/dlq.mdx#rest-api).

### `onceboxJdbcTemplate` is not a default candidate

oncebox works through its own `JdbcTemplate`, now declared with `defaultCandidate = false`. Code that injects a
`JdbcTemplate` by type gets Spring Boot's template, and `spring.jdbc.template.*` applies to it. See
[JdbcTemplate](reference/persistence.md#jdbctemplate).

## Startup checks

All of the setups below started under 2.0.0. Under 2.0.1 each one stops the context at startup. The exact messages
and fixes are in [Troubleshooting](troubleshooting.md#the-context-fails-to-start).

### Batch sizes and polling values

| Setting                                                       | 2.0.0                                                            | 2.0.1                    |
|---------------------------------------------------------------|------------------------------------------------------------------|--------------------------|
| any `batch-size` of `0` or below                              | silently replaced by the default; for events it reached the database (`LIMIT 0` left the type unprocessed) | fails startup |
| `fixed-delay` of `0` or below, negative `initial-delay`       | failed later, when the scheduler started, without naming the property | fails startup       |
| adaptive `min-fixed-delay` of `0`, `multiplier` of `1` or below | a delay that never grew, `0` meant a query loop on an empty table | fails startup          |
| an event or job switched to another polling `type` than its defaults | inherited placeholder delays (`fixed-delay` `0`, `multiplier` `NaN`) | fails startup, naming the missing delay |

If you switch one event type to `fixed` over adaptive defaults, give it its own `fixed-delay`. If you switch it to
`adaptive` over fixed defaults, give it `min-fixed-delay`, `max-fixed-delay` and `multiplier`. See
[Validation](reference/polling.md#validation).

### Oracle before 23ai

On Oracle releases with the 1000-element `IN` list limit (`ORA-01795`), every batch size above 1000 now fails
startup. Before, such a batch failed at run time. See [Oracle batch sizes](reference/persistence.md#oracle-batch-sizes).

### Kafka template of the outbox

The template the outbox sends through is now checked at startup:

- a **transactional** template (`transaction-id-prefix` set) fails startup;
- a **value serializer** other than `StringSerializer` fails startup;
- **`acks=0`** fails startup instead of logging a warning. To keep it, set
  `oncebox.outbox.sender.fail-on-unsafe-acks: false`.

If your application's own template is transactional or serializes values as JSON, give the outbox a separate
`KafkaTemplate<String, String>` and name it in `oncebox.outbox.sender.bean-name`. Each check is a bean that you can
replace or switch off, see [Startup checks of the template](reference/messaging.md#startup-checks-of-the-template).

The idempotence warning is now logged only when `enable.idempotence` is explicitly `false`.

### Inbox without mappings

An inbox without `oncebox.inbox.mappings`, or with an empty map, now fails startup with a message that names the
property. Before:

- on Kafka, startup failed with a bare `NullPointerException`;
- on RabbitMQ, startup failed with `mappings cannot be null`;
- an empty map started, and then every event failed to convert.

There are three fixes:

- add the mappings;
- define your own converter bean;
- set `oncebox.inbox.fail-on-empty-mappings: false`.

See [Deserialization](reference/inbox.md#deserialization).

## Changed defaults

### Thread pool size

`oncebox.thread-pool-size` used to default to the number of available processors, at most 5. It now defaults to
one thread per poller and job:

- every event type;
- stuck recovery;
- both DLQ transfers;
- every enabled cleanup.

A configured value is used as it is.

The new default has no upper limit, and every thread may hold a database connection. With many event types, check
that the connection pool is large enough, see [Thread pool](reference/polling.md#thread-pool).

### Inbox cleanup runs without its property

In 2.0.0 the inbox cleanup ran only with an explicit `oncebox.inbox.clean-up.enabled: true`. Without that property,
`inbox_events` grew without limit, although the documentation already said cleanup was on by default. It now runs
when the property is absent. Check `oncebox.inbox.clean-up.ttl` (default `24h`) before you upgrade: on the first run,
the cleanup deletes every id older than the TTL.

### DLQ cleanup follows its own property

The DLQ cleanup used to depend on `oncebox.outbox.clean-up.enabled`, the outbox cleanup. It now follows
`oncebox.outbox.dlq.clean-up.enabled` (default `true`) while the DLQ is enabled. A service that switched the outbox
cleanup off had no DLQ cleanup in 2.0.0. After the upgrade, its `RESOLVED` DLQ events start being deleted after
`oncebox.outbox.dlq.clean-up.ttl`. That cleanup needs the `oncebox_jobs` table, which 2.0.0 did not create for this
configuration: the migration modes create it, with mode `none` create it yourself.

## Behaviour changes

### RabbitMQ

- **Unroutable events fail.** The sender publishes with the `mandatory` flag. An event that no queue is bound for is
  returned by the broker. It is marked failed and retried, and it ends up in the DLQ. In 2.0.0 such an event was
  confirmed, marked `PROCESSED` and lost. A missing binding therefore now shows up as failures and DLQ entries, see
  [Routing](reference/messaging.md#routing).
- **The `mandatory` startup check is gone.** The starter no longer complains about a `RabbitTemplate` without
  `mandatory=true`, because the sender sets the flag itself.
- **Broker alarms do not burn retries.** While RabbitMQ blocks the connection, no batches are loaded, and events stay
  `PENDING`. See [Broker alarms](reference/messaging.md#broker-alarms).
- **A new startup warning** is logged when `spring.rabbitmq.channel-rpc-timeout` is not below
  `oncebox.outbox.stuck-recovery.max-batch-processing-time`. With the defaults it is always logged. Set the channel
  timeout to, for example, `60s`.

### Outbox

- **Failed job runs are counted as failed.** In 2.0.0 every poller and job swallowed its exceptions, so
  `oncebox_failed_tasks_total` stayed at zero. A failed run is now counted, and adaptive polling backs off after it.
  Alerts on this metric may start firing after the upgrade.
- **Metrics count what was written.** `outbox_events_rate_total` counts the rows actually marked `PROCESSED`, and DLQ
  moves are counted after commit. The same traffic may show slightly lower numbers.
- **Shutdown.** A batch interrupted by shutdown still writes its outcome. Its unconfirmed events count as one attempt
  and are retried after the backoff. In 2.0.0 they waited for stuck recovery.
- **Lock durations reach `oncebox_jobs` on every start.** Before, a change of `lock-at-least-for`,
  `lock-at-most-for` or the polling they are derived from was ignored once the job row existed.

### Inbox

- **The cache is written after commit.** In 2.0.0 an id reached the inbox cache before the caller's transaction
  committed. After a rollback the redelivery was skipped until the cache entry expired, so the event was lost. Now the
  id is cached only after commit, see [Cache](reference/inbox.md#cache).
- **Batch order is kept.** The batch `consume` methods pass the new messages to the operation in the order they were
  received. In 2.0.0 the order was a hash order.
- **The Kafka auto-commit warning** now says that events are redelivered, not lost. The setting itself did not change.

### DLQ API

- A `DlqFilter`, or a batch request, with both `eventType` and `ids` is rejected with `InvalidDlqFilterException`.
  In 2.0.0 a direct call of the service or the repository with both changed every event of the type. A filter with
  neither is still valid for reading and counting, but the repository's update and delete reject it.

## Java API changes

These changes matter only if your code uses the types directly:

| 2.0.0                                                            | 2.0.1                                                            |
|------------------------------------------------------------------|------------------------------------------------------------------|
| `io.github.dmitriyiliyov.oncebox.core.locks.DistributedLockRepository` | `io.github.dmitriyiliyov.oncebox.core.DistributedLockRepository` |
| `io.github.dmitriyiliyov.oncebox.core.locks.OnceboxJob`          | `io.github.dmitriyiliyov.oncebox.core.OnceboxJob`                |
| `io.github.dmitriyiliyov.oncebox.starter.OnceboxJobCreateCommand`, `DefaultOnceboxJobCreateCommand` | `io.github.dmitriyiliyov.oncebox.core.OnceboxJobCreateCommand`, one implementation per dialect; the default one is removed |
| `OnceboxRepositoryFactory`                                       | new interface method `createOnceboxJobCreateCommand`             |
| `OutboxManager.finalizeBatch`                                    | returns a `FinalizationResult` with the processed and failed counts; new method `releaseBatch` |
| `OutboxDlqTransferScheduler` taking a supplier of `TransferPropertiesHolder` | takes the `TransferPropertiesHolder` itself             |
| `getPoolingDefaults()` of the event defaults properties          | `getPollingDefaults()`                                           |
| `getDetail()` of the DLQ API exceptions                          | `getMessage()`                                                   |
| `OutboxDlqEventNotFoundException(String detail)`                 | removed                                                          |
| `OutboxSender`                                                   | new default method `isAvailable()`; a sender that wraps another one must delegate it, see [Custom sender](reference/messaging.md#custom-sender) |

The SQL scripts in the starter jar moved from `psql/*.sql`, `mysql/*.sql` and `oracle/*.sql` to
`db/oncebox/<postgresql|mysql|oracle>/<feature>/V1__*.sql`. Update any reference to them in your own migrations.

In `@OutboxPublish` expressions, arguments are now available as `#p0` and `#a0`, and parameter names are read from
the target class. The `args[i]` variables are removed; they could not be reached from an expression anyway. See
[@OutboxPublish](reference/publishing.md#outboxpublish).

## Everything else

The rest of the changes are fixes that need no action, see the [Release Notes](release-notes.md#201).
