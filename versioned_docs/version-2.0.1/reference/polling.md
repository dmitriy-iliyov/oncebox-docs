---
id: polling
title: "Polling Strategies, Thread Pool and Distributed Lock"
sidebar_label: "Polling"
description: "Fixed and adaptive polling in oncebox, sizing the shared thread pool for event types and background jobs, and the distributed lock of the cleanup jobs."
sidebar_position: 9
---

# Polling

Every scheduled task - one per event type, plus stuck recovery, cleanups and DLQ transfers - has its own `polling`
section and runs on its own schedule.

## Strategies

### Fixed

A constant delay between iterations, whatever the last iteration found.

```yaml
polling:
  type: fixed
  initial-delay: 300s
  fixed-delay: 2s
```

Predictable and easy to reason about. It issues the same number of queries when idle as under load, so use it when a
maximum delivery delay matters more than database load.

### Adaptive

The delay grows while there is little to do and drops back once a run fills its batch:

- an iteration that fills its whole batch (`batch-size` events) resets the delay to `min-fixed-delay`, since more work
  is likely waiting;
- any other iteration - one that finds no events, or fewer than `batch-size` - multiplies the delay by `multiplier`,
  up to `max-fixed-delay`; the delay grows by at least 1ms, so a small delay does not stay in place;
- an iteration that fails backs off the same way, so a database that is down is not hammered.

```yaml
polling:
  type: adaptive
  initial-delay: 300s
  min-fixed-delay: 1s
  max-fixed-delay: 1m
  multiplier: 2.0
```

Adaptive polling keeps an idle service almost silent on the database and drains a backlog at `min-fixed-delay`. A
partial batch does not reset the delay, so an event type whose traffic stays below `batch-size` per poll keeps backing
off to `max-fixed-delay`: its events wait up to `max-fixed-delay` (default `1m`) before they are sent. Where that
latency matters, lower `max-fixed-delay` for the type or use `fixed` polling.

### Properties

| Property          | Meaning                                                |
|-------------------|--------------------------------------------------------|
| `type`            | `fixed` or `adaptive`                                  |
| `initial-delay`   | Delay before the first iteration after startup         |
| `fixed-delay`     | Delay between iterations, `fixed` only                 |
| `min-fixed-delay` | Smallest delay, `adaptive` only                        |
| `max-fixed-delay` | Largest delay, `adaptive` only                         |
| `multiplier`      | Growth factor of the delay while idle, `adaptive` only |

There are no global polling defaults: each group (event defaults, stuck recovery, cleanup, DLQ) has its own, listed in
[Configuration](configuration.md).

### Validation

The values are checked at startup, and a value out of range fails the context with a message that names the property
with its section, for example `'events.order-created.polling.fixed-delay' cannot be negative or 0`:

| Property          | Allowed                          |
|-------------------|----------------------------------|
| `initial-delay`   | `0` or more                      |
| `fixed-delay`     | above `0`                        |
| `min-fixed-delay` | above `0`, not above `max-fixed-delay` |
| `multiplier`      | above `1`                        |
| `batch-size`      | above `0`, in every section; a disabled cleanup is not checked |

A task inherits delays only from defaults of the **same polling type**. Switching one event type or job to `fixed`
over adaptive defaults needs an explicit `fixed-delay`; switching it to `adaptive` over fixed defaults needs
`min-fixed-delay`, `max-fixed-delay` and `multiplier`. Otherwise the context fails to start, naming the missing
property.

:::tip initial-delay
The defaults delay every task by 5 minutes after startup. Lower `initial-delay` in development and tests, or nothing
is published for the first minutes after the application starts.
:::

## Thread pool

All tasks share one scheduler pool, `oncebox.thread-pool-size`. By default it has one thread per task, so a slow
send of one event type does not hold back the others:

| Side   | Tasks                                                                                         |
|--------|-----------------------------------------------------------------------------------------------|
| Outbox | 1 per event type + stuck recovery + cleanup when enabled + 2 DLQ transfers and the DLQ cleanup when the DLQ is enabled |
| Inbox  | cleanup when enabled                                                                          |

That is `2 + n` with the defaults and `5 + n` with the DLQ, where `n` is the number of event types, plus `1` if the
service also runs the inbox; at least `1`. A configured value is used as is.

There is no upper limit, and every task may hold a database connection at once. With many event types, size the
connection pool for it - HikariCP has 10 connections by default - or set `oncebox.thread-pool-size` lower and accept
that tasks queue behind each other and polling delays stretch.

## Distributed lock

Cleanup jobs run on one instance at a time. They take a lock in the `oncebox_jobs` table:

```yaml
oncebox:
  distributed-lock:
    resolve-by-polling-properties: true
    lock-at-least-for: 1s
    lock-at-most-for: 1m
```

| Property                        | Meaning                                                                                       | Default |
|---------------------------------|-----------------------------------------------------------------------------------------------|---------|
| `resolve-by-polling-properties` | Derive the lock times from each job's polling settings (`fixed-delay`, or `min-fixed-delay` and `max-fixed-delay`) | `true`  |
| `lock-at-least-for`             | Minimum time a lock is held, used when `resolve-by-polling-properties` is `false`              | `1s`    |
| `lock-at-most-for`              | Time after which another instance may take a lock its holder did not release, used when `resolve-by-polling-properties` is `false` | `1m`    |

The lock durations are written to `oncebox_jobs` on every start, so a change of these properties, or of the polling
they are derived from, takes effect after a restart. A lock another instance holds is kept.

Event pollers and stuck recovery do not need the lock: they share the work through `SKIP LOCKED`.
