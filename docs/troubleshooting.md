---
id: troubleshooting
title: "Troubleshooting Outbox and Inbox Errors"
sidebar_label: "Troubleshooting"
description: "Startup errors, runtime failures and silent misbehaviour of oncebox with their causes and fixes, searchable by the exact text of the error message."
sidebar_position: 5
---

# Troubleshooting

Symptoms grouped by when they show up, each with its cause and the fix. Search the page for the text of your error.

## The context fails to start

### No database dialect

The starter bundles no database dialect, so without one there is nothing to wire the repositories from, and the error
does not name the missing module. Add exactly one of `oncebox-postgresql`, `oncebox-mysql`, `oncebox-oracle`, see
[Persistence](reference/persistence.md#databases).

### Outbox without a sender

```
'sender' cannot be null
```

The outbox is on, because `oncebox.outbox.enabled` defaults to `true`, but it has no `sender`. An inbox-only service
sets `oncebox.outbox.enabled: false` explicitly. Leaving the `outbox` block out is not enough in 2.0.1: the outbox
configuration still loads and fails at startup.

### Inbox cache without a name

```
'cache-name' cannot be null
```

`oncebox.inbox.cache.enabled` is `true`, but `cache-name` is not set. Set a name unique to the service, see
[Inbox](reference/inbox.md#cache). The name must also match a cache of a `CacheManager` bean the application
provides, and `oncebox-inbox-cache` has to be on the classpath.

### Emergency timeout not below the stuck threshold

```
'sender.emergency-timeout' (...) must be less than 'stuck-recovery.max-batch-processing-time' (...)
```

A batch still being sent would be recovered as stuck and published twice. Lower
`oncebox.outbox.sender.emergency-timeout` or raise `oncebox.outbox.stuck-recovery.max-batch-processing-time`.

### Two idempotent consumers to choose from

```
NoUniqueBeanDefinitionException: ... IdempotentConsumer
```

The inbox registers two consumers and neither is primary. Mark the injection point with `@TransactionalConsumer` or
`@NonTransactionalConsumer`, see [choosing a consumer](reference/inbox.md#choosing-a-consumer). With Lombok's
`@RequiredArgsConstructor` the annotation on the field does not reach the constructor unless `lombok.config` copies
it - the lines are in the same section.

### Inbox without mappings

```
Inbox is configured without 'inbox.mappings': the inbox message converter maps an event type to the class its
payload is read into, so without mappings no event can be converted. ...
```

An inbox on Kafka or RabbitMQ without `oncebox.inbox.mappings`, or with an empty map. Map every consumed event type to
its payload class:

```yaml
oncebox:
  inbox:
    mappings:
      order-created: "com.example.OrderCreatedDto"
```

If your listeners read raw records and convert payloads themselves, there are two other ways out:

- define your own converter bean named `inboxKafkaRecordMessageConverter` or `inboxRabbitMessageConverter`; it
  replaces the built-in one together with its check;
- set `oncebox.inbox.fail-on-empty-mappings: false`. The context then starts with a warning, and every event that
  reaches the built-in converter fails to convert.

See [Deserialization](reference/inbox.md#deserialization).

### A batch size or a polling delay out of range

```
'events.order-created.batch-size' cannot be negative or 0
'stuck-recovery.polling.fixed-delay' cannot be negative or 0
'dlq.transfer-to.polling.multiplier' must be greater than 1
```

The message names the property with its section. The limits are listed in
[Polling](reference/polling.md#validation): every `batch-size` above `0`, `fixed-delay` and `min-fixed-delay` above
`0`, `initial-delay` not negative, `multiplier` above `1`, and `min-fixed-delay` not above `max-fixed-delay`.

### A delay that cannot be null after switching the polling type

```
'events.order-created.polling.fixed-delay' cannot be null
```

The task switches to another polling `type` than the defaults it inherits from, and the delays of that type are not
set. Delays are inherited only from defaults of the same polling type: a task switched to `fixed` over adaptive
defaults needs its own `fixed-delay`, and one switched to `adaptive` over fixed defaults needs `min-fixed-delay`,
`max-fixed-delay` and `multiplier`. See [Polling](reference/polling.md#validation).

### A batch size above 1000 on Oracle

```
'oncebox.outbox.events.order-created.batch-size' must not be greater than 1000 on Oracle: a batch is passed to the
database as a single IN list, and Oracle rejects an IN list of more than 1000 expressions (ORA-01795)
```

The database is an Oracle release before 23ai, which limits an `IN` list to 1000 elements. Lower the named batch size
to 1000 or less, see [Persistence](reference/persistence.md#oracle-batch-sizes).

### A transactional Kafka template

```
KafkaTemplate bean '...' is transactional ('spring.kafka.producer.transaction-id-prefix' is set): outbox sends
outside a Kafka transaction, so every send would fail and every event would end up in the DLQ. ...
```

The outbox resolved the application's transactional `KafkaTemplate`. Give the outbox a separate non-transactional
`KafkaTemplate<String, String>` and name it in `oncebox.outbox.sender.bean-name`, see
[Startup checks of the template](reference/messaging.md#startup-checks-of-the-template).

### A Kafka template with another value serializer

```
KafkaTemplate bean '...' uses value serializer '...': outbox payloads are already JSON strings and must be sent as
is, any other serializer encodes them again and consumers cannot read them. ...
```

Usually the application's template serializes values as JSON. Either set
`spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer`, or give the outbox a
separate `KafkaTemplate<String, String>` through `oncebox.outbox.sender.bean-name`. The same applies to the message
that the serializer class `cannot be loaded`: check the class name in `spring.kafka.producer.value-serializer`.

### Kafka acks=0

```
KafkaTemplate bean '...' is configured with 'acks=0': the producer does not wait for the broker, so an event is
marked PROCESSED even if the broker never stored it. ...
```

Set `spring.kafka.producer.acks=all`, or point `oncebox.outbox.sender.bean-name` to a separate template with
`acks=all`. To accept losing events, set `oncebox.outbox.sender.fail-on-unsafe-acks: false`: the context then starts
and logs a warning on every start.

### Schema mode without its tool

```
OnceboxSchemaMigratorSupplier not found for mode=FLYWAY
```

`oncebox.schema.mode` is `flyway` (or `liquibase`), but the tool or the oncebox module of that mode is not on the
classpath. The starter declares both modules as optional; add `oncebox-flyway` and `flyway-core` (or
`oncebox-liquibase` and `liquibase-core`), see [Schema Migrations](reference/schema.md#modes).

### A migration fails

```
OnceboxMigrationException: Migration of oncebox feature '...' failed on database '...'
```

The cause is the error of Flyway, Liquibase or JDBC. With `flyway` the usual one is the missing Flyway module of the
database - `flyway-database-postgresql`, `flyway-mysql` or `flyway-database-oracle`. On MySQL older than 8.0.13 the
scripts fail on their expression defaults (`DEFAULT (UTC_TIMESTAMP(6))`).

### Channel RPC timeout not below the stuck threshold

```
'spring.rabbitmq.channel-rpc-timeout' (...) of RabbitTemplate bean '...' is not less than
'stuck-recovery.max-batch-processing-time' (...): a batch waiting for a channel can be recovered and sent twice.
```

A warning, not a failure: the context starts. With the defaults it is always logged, since the RabbitMQ client waits
10 minutes and the stuck threshold is `300s`. Set `spring.rabbitmq.channel-rpc-timeout` below the threshold, for
example `60s`, or raise `oncebox.outbox.stuck-recovery.max-batch-processing-time`, see
[Broker alarms](reference/messaging.md#broker-alarms).

### Spring Boot's Flyway refuses the database

```
Found non-empty schema(s) ... but no schema history table
```

Thrown by Spring Boot's own Flyway, not by oncebox: adding `flyway-core` switched it on, and the database already has
tables. Set `spring.flyway.enabled: false` if the application has no Flyway migrations of its own, or
`spring.flyway.baseline-on-migrate: true` if it starts using Flyway, see [Schema Migrations](reference/schema.md#flyway).

### Spring Boot's Liquibase finds no changelog

Also Spring Boot's own Liquibase, switched on by `liquibase-core`: it fails when there is no
`db/changelog/db.changelog-master.yaml`. Without a changelog of your own set `spring.liquibase.enabled: false`;
oncebox's Liquibase does not read `spring.liquibase.*`.

## Errors at runtime

### Publishing outside a transaction

```
IllegalTransactionStateException: No existing transaction found for transaction marked with propagation 'mandatory'
```

`OutboxPublisher#publish` - or a method with `@OutboxPublish` - was called outside a transaction. Storing an event
outside the business transaction gives no atomicity, so oncebox refuses it. Call it from a `@Transactional` method,
see [Transactions](reference/publishing.md#transactions).

### A missing oncebox table

A query fails on a missing `outbox_events`, `outbox_dlq_events`, `inbox_events` or `oncebox_jobs`. `oncebox.schema.mode` is not set, and
its default `none` creates nothing; the log says so at startup:

```
'schema.mode' is NONE, oncebox does not create its tables, the application has to create them
```

Set a mode, see [Schema Migrations](reference/schema.md).

## Wrong behaviour without an error

### Nothing is sent for the first minutes

Every poller waits `polling.initial-delay` before its first run, `5m` by default. Until then published events stay
`PENDING` in `outbox_events`. In local runs and tests lower it:

```yaml
oncebox:
  outbox:
    defaults:
      polling:
        initial-delay: 1s
```

### Annotated methods publish nothing

The `@OutboxPublish` aspect is registered only when AspectJ is on the classpath, and the starter does not bring it.
Add `org.springframework.boot:spring-boot-starter-aop`. Publishing through `OutboxPublisher` does not need it.

### Events are sent later than the polling settings promise

The thread pool is shared by all pollers and jobs. By default it has a thread for each of them, but an explicit
`oncebox.thread-pool-size` below that makes tasks queue behind each other, and every delay stretches. Count the tasks
in [Thread pool](reference/polling.md#thread-pool), or remove the setting.

### RabbitMQ events fail and go to the DLQ

The exchange has no binding for the event type. The broker returns such an event as unroutable, and the outbox marks
it failed; after its retries it moves to the DLQ. Bind the event type, then retry the events from the DLQ, see
[Routing](reference/messaging.md#routing).

### RabbitMQ events stay pending

RabbitMQ has raised a memory or disk alarm and blocked the connection. The outbox loads no batches meanwhile, and
the events keep their retries; they are sent once the alarm clears. Check the broker, see
[Broker alarms](reference/messaging.md#broker-alarms).

### Pollers deadlock on MySQL

Under InnoDB's default `REPEATABLE READ` the `SKIP LOCKED` polling takes gap locks. Run the datasource at
`READ COMMITTED`, see [MySQL isolation level](reference/persistence.md#mysql-isolation-level).

### A consumer silently skips events another service consumed

Several services share one inbox `cache-name` in one cache store. The cache key is the event id alone, so the first
service to consume an event marks it for all of them. Put the service into the name -
`"<service-name>:oncebox:inbox"`, see [Inbox](reference/inbox.md#cache).

### One of two listeners of the same event never runs

The inbox records an event by its id, whichever consumer recorded it: the first listener to record it handles the
event, the other skips it. Do both in one listener, or publish a separate event for the second action.

### A failed database change is not retried

The operation runs through the `@NonTransactionalConsumer`, which records the id before the operation and keeps it on
failure - at-most-once by design. For a database change use `@TransactionalConsumer`, see
[Inbox guarantees](reference/guarantees.md#inbox-guarantees).

### The payload is not converted to its class

The publisher sends plain JSON; only the inbox container factories turn it into the class from
`oncebox.inbox.mappings`. Check that the listener names `containerFactory = "inboxKafkaListenerContainerFactory"` (or
`"inboxRabbitListenerContainerFactory"`) and that the keys of `mappings` are exactly the event types the outbox
publishes under, see [Deserialization](reference/inbox.md#deserialization).

### Every idempotency check hits the database

The inbox has no `cache` block. The log warns about it once at startup; add a cache if the read load matters, see
[Inbox](reference/inbox.md#cache).

### Failed events pile up in the outbox table

The DLQ is disabled by default, so events that exhausted their retries stay `FAILED` in `outbox_events`. Enable it
with `oncebox.outbox.dlq.enabled: true`, see [Dead Letter Queue](reference/dlq.mdx).

### Events are lost although the outbox reports them sent

The broker side is not set up for at-least-once. oncebox waits for the broker's acknowledgement but does not
configure the broker:

- a Kafka producer with `acks=1` - the starter warns at startup, and `acks=0` starts only with
  `oncebox.outbox.sender.fail-on-unsafe-acks: false`, see [Apache Kafka](reference/messaging.md#apache-kafka);
- a Kafka consumer whose error handler has no recoverer - after its retries the offset of a failing record is
  committed although the event was never processed, see
  [Consumer acknowledgement](reference/messaging.md#consumer-acknowledgement).
