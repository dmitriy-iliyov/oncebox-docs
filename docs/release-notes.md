---
id: release-notes
title: "oncebox Release Notes"
sidebar_label: "Release Notes"
description: "What changed in each oncebox release: highlights, upgrade steps, breaking changes, new features and fixes."
---

# Release Notes

Releases of the 2.x line. Older releases are on
[GitHub Releases](https://github.com/dmitriy-iliyov/oncebox/releases). Step-by-step upgrade instructions are in the
[Migration Guide](migration.md).

## 2.0.1

Released 2026-12-15. [On GitHub](https://github.com/dmitriy-iliyov/oncebox/releases/tag/v2.0.1).
A reliability release: fixes in RabbitMQ sending, shutdown, the inbox cache, cleanup and metrics, plus startup checks for configurations that used to fail silently. It also adds schema migrations through Flyway and Liquibase.

**Upgrading from 2.0.0 needs changes in the application**, see **Upgrading from 2.0.0** below. The tables themselves are unchanged.

### Highlights

- **Schema migrations.** oncebox creates its tables through Flyway, Liquibase or a development runner, next to the application's own migrations and with a history of its own.
- **No annotation needed.** The starter registers through Spring Boot auto-configuration, `@EnableOncebox` is gone.
- **RabbitMQ outages no longer spend retries.** While the broker blocks the connection, no new batches are loaded and events stay `PENDING` instead of failing their way into the DLQ. Only a batch caught in the middle of sending uses a retry.
- **Misconfiguration fails at startup**, with a message naming the exact property, for example `'inbox.clean-up.batch-size'`.

### Upgrading from 2.0.0

1. **Remove `@EnableOncebox`.** The annotation no longer exists, and nothing replaces it.
2. **Set `oncebox.schema.mode`.** It replaces `oncebox.tables.auto-create`, which is no longer read. The old default created the tables; the new default, `NONE`, creates nothing. Tables created by 2.0.0 are kept and can be taken over by `FLYWAY` or `LIQUIBASE`.

   | Mode        | What runs                                   | Needs on the classpath                                          |
   |-------------|---------------------------------------------|-----------------------------------------------------------------|
   | `FLYWAY`    | a separate Flyway instance per feature      | `oncebox-flyway`, `flyway-core`, the Flyway module of the database |
   | `LIQUIBASE` | a separate changelog per feature            | `oncebox-liquibase`, `liquibase-core`                           |
   | `DEV`       | idempotent scripts on every start, no history | nothing extra                                                 |
   | `NONE`      | nothing, the application owns the tables    | -                                                               |

   Adding `flyway-core` or `liquibase-core` also switches on Spring Boot's own integration. If the application does not use it, set `spring.flyway.enabled` or `spring.liquibase.enabled` to `false`. Details: [Schema Migrations](reference/schema.md).
3. **Check the inbox cleanup.** It now runs by default, as documented, so records older than its `ttl` are deleted from `inbox_events`. Set `oncebox.inbox.clean-up.enabled: false` to keep them.
4. **Check the DLQ cleanup.** It now follows `oncebox.outbox.dlq.clean-up.enabled` instead of `oncebox.outbox.clean-up.enabled`, and is on by default when the DLQ is enabled. If you had the outbox cleanup off and the DLQ on, resolved DLQ events are now deleted after their `ttl`, and the cleanup needs the `oncebox_jobs` table, which 2.0.0 did not create for this configuration. With mode `NONE`, create it yourself.
5. **Size the connection pool.** The default `thread-pool-size` is now one thread per job instead of the number of processors (at most 5). With many event types the jobs may hold many connections at once; set `oncebox.thread-pool-size` to limit them.
6. **Add springdoc yourself** if you use Swagger UI for the DLQ REST API: it is now an optional dependency of `oncebox-dlq-api`.
7. **RabbitMQ: check that every outbox exchange has a bound queue.** An event that cannot be routed is now a failed send: it is retried and then moved to the DLQ.
8. **Update references to the SQL scripts** in the starter jar: `psql/*.sql`, `mysql/*.sql` and `oracle/*.sql` are now `db/oncebox/<postgresql|mysql|oracle>/<feature>/V1__*.sql`.

#### Configurations that no longer start

- A `batch-size` of 0 or below. It used to be replaced by the default, or to reach the database for `events`.
- A `fixed-delay` or `min-fixed-delay` of 0 or below, a negative `initial-delay`, an adaptive `multiplier` of 1 or less.
- An event type that switches the polling type of `defaults`, or a DLQ transfer that switches the one of `dlq.polling`, without setting its own delays and, for adaptive polling, its own `multiplier`.
- An inbox that uses a built-in converter without `mappings`, unless `oncebox.inbox.fail-on-empty-mappings` is `false`.
- A transactional outbox `KafkaTemplate`, or one whose value serializer is not `StringSerializer`.
- `acks=0` on the outbox Kafka producer, unless `oncebox.outbox.sender.fail-on-unsafe-acks` is `false`.
- On an Oracle release that limits an IN list to 1000 expressions, any batch size above 1000.

#### API for custom implementations

- `OutboxManager.finalizeBatch` returns a `FinalizationResult` with the number of rows written as processed and as failed. `OutboxManager` has a new method, `releaseBatch`.
- `DistributedLockRepository` and `OnceboxJob` move from `core.locks` to `core`, and `OnceboxJobCreateCommand` from the starter to `core`. `DefaultOnceboxJobCreateCommand` is replaced by one command per database.
- `OnceboxRepositoryFactory` has a new abstract method, `createOnceboxJobCreateCommand`.
- `OutboxDlqTransferScheduler` takes a `TransferPropertiesHolder` instead of a supplier of it.
- `getPoolingDefaults` of the event defaults is renamed to `getPollingDefaults`.
- DLQ API exceptions carry their text in `getMessage`; `getDetail` and the `OutboxDlqEventNotFoundException(String)` constructor are removed.
- `DlqFilter.Builder` rejects a filter with both an event type and ids.
- Classes built by hand reject `null` collaborators with a `NullPointerException` naming the argument.

### New

- `oncebox-flyway` and `oncebox-liquibase` modules, and the property `oncebox.schema.mode`. A failed migration stops the startup with an `OnceboxMigrationException` naming the feature and the database.
- `OutboxSender.isAvailable()`: a custom sender can report that its broker does not accept events, and no batch is loaded meanwhile. It returns `true` by default.
- `OutboxKafkaTemplateChecker` beans check the outbox `KafkaTemplate` at startup. An application can add its own check or replace a built-in one by its bean name.
- Descriptions and default values of the properties in the configuration metadata, for completion in the IDE.

### Fixed

#### Outbox

- RabbitMQ: an event the broker could not route to any queue was marked as processed. It is now a failed send.
- RabbitMQ: while the broker blocked the connection on a memory or disk alarm, events spent all their retries and moved to the DLQ.
- RabbitMQ: a channel that dies in the middle of a batch fails the unconfirmed events at once instead of after the emergency timeout, and listeners no longer stay on the cached channel after a batch.
- A batch interrupted by shutdown writes its outcome before the connection pool closes, instead of waiting for stuck recovery.
- Adaptive polling could query an empty table in a hot loop when its delay could not grow.
- In a container with one or two processors, a slow send of one event type held back the other types and stuck recovery.
- `@OutboxPublish` expressions can read the method arguments as `#p0` or `#a0`, and by name when the class is compiled with `-parameters`.

#### Inbox

- The inbox cache recorded an event id before the surrounding transaction committed. After a rollback the redelivered event was skipped until the cache entry expired.
- Inbox cleanup did not run unless it was enabled explicitly, so `inbox_events` grew without limit.
- Batch consumption passes messages to the operation in the order they were received.
- On Oracle releases that limit an IN list to 1000 expressions, consuming a larger batch failed with `ORA-01795`.
- The Kafka warning about `enable.auto.commit=true` no longer claims that events are lost: they are redelivered more often after a crash.

#### DLQ

- A `DlqFilter` with both an event type and ids changed every event of the type instead of the selected ones.
- The DLQ cleanup ignored its own `enabled` property and did not run when the outbox cleanup was off.

#### Jobs and metrics

- Changed lock durations reach `oncebox_jobs` on the next start. They used to stay as first inserted.
- A failed job is counted as a failed run. The failures were swallowed, so the metric stayed at zero and adaptive polling did not see them.
- The processed events counter grows by the rows actually written, and the counter of moves to the DLQ only after the commit.

### Improved

- Error messages name a property together with its section and, for events, the event type.
- A warning at startup when the channel RPC timeout of the `RabbitTemplate` is not below `stuck-recovery.max-batch-processing-time`, since a batch could then be sent twice.
- `onceboxJdbcTemplate` is no longer a candidate for injection by type, so the application gets its own `JdbcTemplate`.
- The documentation now lives on its own site.

### Contributors

Thank you for the pull requests in this release:

- tests: @samirsahoo (#65), @aahanaahir22 (#64), @Sahas2711 (#62), @kamruzzaman (#59)
- documentation: @emreocell (#51), @dev0nsh (#48, #50), @YuuGR1337 (de4a459), @ShafeelxAhmed (#46), @agenticsymphony-tech (#45)
- example: @BhadaneAaditya (#49)

**Full changelog**: https://github.com/dmitriy-iliyov/oncebox/compare/v2.0.0...v2.0.1

## 2.0.0

Released 2026-10-15. [On GitHub](https://github.com/dmitriy-iliyov/oncebox/releases/tag/v2.0.0).
The library is now named by its two mechanisms, **outbox** and **inbox**, every time is taken from the database
clock instead of the JVM, and the inbox gets a second, at-most-once consumer. Configuration keys, tables, metrics,
bean names and message headers change, so this is a major version.

### Highlights

- **Two idempotent consumers.** `TransactionalIdempotentConsumer` (effectively-once: the event id and the operation
  share one transaction) and `NonTransactionalIdempotentConsumer` (at-most-once: the id is committed before the
  operation runs, for side effects that must not repeat, such as sending an email). A listener chooses one with
  `@TransactionalConsumer` or `@NonTransactionalConsumer`.
- **Time zone independent.** Stuck-batch recovery, retry scheduling and every cleanup compare against the database
  clock, so instances in different time zones agree on what is stuck or expired.
- **Fencing of captured batches.** Each capture writes a lock token, and a poller that stalled past stuck recovery
  can no longer overwrite the outcome of the poller that captured the batch after it.
- **DLQ REST API errors as RFC 9457 `ProblemDetail`**, with a type URI per error and validation errors listed by field.

### Breaking changes

#### Naming

- **Properties:** `oncebox.publisher.*` to `oncebox.outbox.*`, `oncebox.consumer.*` to `oncebox.inbox.*`.
- **Annotation:** `@EnableOutbox` to `@EnableOncebox`.
- **Classes:** `OutboxIdempotentConsumer` to `IdempotentConsumer`, `OutboxEventIdExtractor` to `EventIdExtractor`,
  `OutboxHeaders` to `OnceboxHeaders`, `OutboxHeadersUtils` to `OnceboxHeadersUtils`.
- **Packages:** `*.publisher` to `*.outbox`, `*.consumer` to `*.inbox`; `OutboxEvent`, `EventStatus` and
  `SenderResult` move from `core.outbox.domain` to `core.outbox`.
- **Artifacts:** `oncebox-consumer-cache` to `oncebox-inbox-cache`; `oncebox-messaging` is merged into `oncebox-core`.
- **Tables:** `outbox_consumed_events` to `inbox_events`, `outbox_jobs` to `oncebox_jobs`.
- **Metrics:** `consumed_outbox_*` to `inbox_*`; `outbox_*_tasks_total`, `outbox_task_processing_duration` and
  `outbox_polling_delay_milliseconds` to `oncebox_*`; the `task_type` value `outbox-consumed-cleanup` is now
  `inbox-cleanup`. The bundled Grafana dashboards are renamed accordingly.
- **Message headers:** `outbox_event_{id,type,payload_type}` to `oncebox_event_*`.
- **Bean names:** the listener container factories and message converters are `inbox*`, shared beans such as
  `onceboxJdbcTemplate` and `onceboxScheduledExecutorService` are `oncebox*`.

#### Inbox

- `IdempotentConsumer` has two implementations, registered as `inboxTransactionalIdempotentConsumer` and
  `inboxNonTransactionalIdempotentConsumer`. **Neither is `@Primary`: injecting `IdempotentConsumer` without
  `@TransactionalConsumer`, `@NonTransactionalConsumer` or `@Qualifier` fails the context.**
- An implementation is replaced through the beans `inboxUndecoratedTransactionalIdempotentConsumer` and
  `inboxUndecoratedNonTransactionalIdempotentConsumer`.
- Within one service an event is handled by one consumer: the inbox records an event by its id alone, whichever
  consumer recorded it.

#### Database

- Every time is set by the database. The time columns are PostgreSQL `TIMESTAMPTZ`, MySQL `DATETIME(6)` holding UTC
  and Oracle `TIMESTAMP WITH TIME ZONE`, with defaults from the database clock; inserts do not write them.
- **MySQL 8.0.13 or newer** is required, for the expression defaults.
- `outbox_events` has a nullable `lock_token` column.
- The starter no longer needs a `Clock` bean. Only the DLQ API error handler reads one: the application `Clock` when
  there is exactly one, the UTC system clock otherwise.

#### API for custom implementations

- The repositories, managers, `DefaultOutboxDlqEventMapper`, `JacksonOutboxSerializer`, `DefaultOutboxProcessor`,
  `DefaultOnceboxJobCreateCommand` and the repository factories no longer take a `Clock`.
- Repository methods take a `Duration age` instead of an `Instant threshold`: `deleteBatchOlderThan`,
  `deleteBatchByStatusOlderThan`, `updateBatchStatusByStatusOlderThan`.
- The outcome of a batch is written by `updateBatchStatusByLockToken` and `partiallyUpdateBatchByLockToken`;
  `OutboxManager.loadBatch` and `finalizeBatch` take the lock token.
- `OutboxManager.finalizeBatch` takes a `Function<Integer, Duration>` giving the delay before the next retry;
  `OutboxEvent` carries it as `retryDelay`.
- A new event is made by `new OutboxEvent(id, eventType, payloadType, payload)`; its times are `null` until it is read
  from the database.
- New methods: `OutboxRepository.saveBatchWithCreatedAt` and `OutboxManager.saveBatchWithCreatedAt`; in
  `AbstractOutboxRepository` `updateBatchStatusByLockTokenSql`, `partiallyUpdateBatchByLockTokenSql` and
  `setCreatedAt`; in `AbstractOutboxDlqApiRepository` `currentTimestampSql`.
- `SqlIdHelper` is `SqlUuidHelper`. A MySQL repository built by hand takes `MySqlResultSetMapper`.
- `OutboxManager.loadBatch(EventStatus, int)` and `OutboxDlqManager.loadAndLockBatch` require a transaction of the
  caller (`MANDATORY`); `finalizeBatch` rejects a negative `maxRetryCount`.
- `moved_at` is set by the database: `OutboxDlqRepository.saveBatch` does not write it, and events made by
  `OutboxDlqEventMapper.toDlqEvent` carry a `null` `movedAt`.
- `InboxRepository.saveIfAbsent(Set)` and `OutboxDlqRepository.saveBatch` and `deleteBatch` throw
  `NullPointerException` on `null`.

#### DLQ REST API

- Errors are `application/problem+json` (RFC 9457) with a `type` under `https://oncebox.io/errors/`, the request path
  as `instance` and a timestamp. Validation errors come as a list of field and message pairs.
- An event in `IN_PROCESS` is answered with **409 Conflict** instead of 400, and `IN_PROCESS` is rejected as a target
  status.

#### Startup checks

- The outbox refuses to start when `sender.emergency-timeout` is not below
  `stuck-recovery.max-batch-processing-time`: a batch still being sent would otherwise be recovered as stuck and
  published twice.

### New

- `@TransactionalConsumer` and `@NonTransactionalConsumer` qualifier annotations for a constructor or method
  parameter, a field or a setter.
- `NonTransactionalIdempotentConsumer` with an at-most-once guarantee; the ids a failed call recorded are logged at
  error.
- Events brought back from the DLQ keep their original `created_at`, start their retries over and are due at once.

### Fixed

- Recovery, retry scheduling and the cleanup of processed events, the DLQ and the inbox no longer depend on the time
  zone of the JVM: an instance in another zone no longer takes a fresh capture for stuck, and no longer deletes
  records too early or too late.
- A stale poller can no longer overwrite the outcome of a newer capture, which could leave a delivered event `FAILED`
  and in the DLQ, or a failed one `PROCESSED`.
- Durations below a second were truncated to whole seconds: a `backoff.delay` of `500ms` retried at once, an
  `emergency-timeout` of `500ms` failed every batch, a sub-second metrics cache ttl expired every value. A fractional
  `backoff.multiplier` lost its fraction (1.5 with 10s gave 10s, 20s, 30s instead of 15s, 22.5s, 33.75s).
- A schedule strategy listener that threw stopped the polling of its event type until restart, and a failing
  `onExecutionSucceeded` was counted as a failed run.
- The inbox cache never hit on in-memory caches (`ConcurrentMapCacheManager`, Caffeine): ids were read as strings and
  written as UUIDs.
- The MySQL DLQ schema shipped by the starter lacked the index on `dlq_status` and `moved_at` used by the DLQ API.
- The Kafka inbox warned about a non-manual `ack-mode`, which is not needed; it now warns when
  `enable.auto.commit=true`, which does lose events.
- DLQ REST API: standard Spring MVC failures (unreadable body, missing parameter, unsupported method) keep their own
  status instead of 500, the 500 response no longer exposes the exception message, and a catch-all
  `@ControllerAdvice` of the application no longer answers DLQ API exceptions in its own format.

### Improved

- Logs carry their context: task, worker, event type, lock token and counts; an empty poll is logged at debug.
- Configuration error messages name the property as the YAML key, for example `'sender.emergency-timeout'`.
- README: the two delivery guarantees, broker acknowledgement settings, cache name uniqueness across services sharing
  a cache store, and corrected property names and defaults.
- The example stack provisions Grafana with the datasource and both dashboards.
