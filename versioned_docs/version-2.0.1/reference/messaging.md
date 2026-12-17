---
id: messaging
title: "Kafka and RabbitMQ Integration"
sidebar_label: "Messaging Integration"
description: "How oncebox publishes to Apache Kafka and RabbitMQ: headers, routing, acknowledgements, recommended producer settings and consumer acknowledgement."
sidebar_position: 7
---

# Messaging Integration

The outbox publishes through an `OutboxSender`. Two implementations are provided, one per broker module:

| Module           | Sender               | Uses                              | `topic` of an event means |
|------------------|----------------------|-----------------------------------|---------------------------|
| `oncebox-kafka`  | `KafkaOutboxSender`  | a `KafkaTemplate<String, String>` | Kafka topic               |
| `oncebox-rabbit` | `RabbitOutboxSender` | a `RabbitTemplate`                | RabbitMQ exchange         |

```yaml
oncebox:
  outbox:
    sender:
      type: kafka                       # or rabbit
      bean-name: "outboxKafkaTemplate"  # only if there are several templates
      emergency-timeout: 120s
```

The template is looked up by type. If the context has more than one, name the one to use with `bean-name`; without it
the context fails to start.

`emergency-timeout` is how long a batch waits for broker acknowledgements. Events that are not acknowledged in time
are counted as failed and retried. It must be less than `oncebox.outbox.stuck-recovery.max-batch-processing-time`,
otherwise the application fails to start: a batch still being sent would be recovered as stuck and published twice.

## Headers

Every message carries three headers:

| Header                       | Constant                            | Type   | Value                                                          |
|------------------------------|-------------------------------------|--------|----------------------------------------------------------------|
| `oncebox_event_id`           | `OnceboxHeaders.EVENT_ID`           | String | Event id, a UUID in text form, used by the inbox for deduplication |
| `oncebox_event_type`         | `OnceboxHeaders.EVENT_TYPE`         | String | Event type, to dispatch when several types share a destination |
| `oncebox_event_payload_type` | `OnceboxHeaders.EVENT_PAYLOAD_TYPE` | String | Class name of the published payload, for further dispatching   |

`OnceboxHeadersUtils` reads them from a Spring `Message` (`extractId`, `extractEventType`).

The body is the payload as stored, JSON by default.

## Apache Kafka

- The message goes to the event's `topic`, with no key: records spread across partitions.
- An event is acknowledged when its send future completes.
- A record that fails asynchronously (its send future completes exceptionally) fails only that event.
- A record that the template rejects synchronously fails only that event if the error is about the record itself
  (`RecordTooLargeException`, `SerializationException`, `InvalidTopicException`,
  `UnknownTopicOrPartitionException`); any other synchronous Kafka exception, such as a metadata timeout, fails the
  whole batch.

Recommended producer settings:

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true
```

### Startup checks of the template

Before the Kafka sender is created, the starter checks the template the outbox sends through - the one named in
`'sender.bean-name'` or the one resolved by type. The checks run in this order:

| Check                                    | Fails startup when                                                    | Warns when                                    |
|------------------------------------------|-----------------------------------------------------------------------|-----------------------------------------------|
| `transactionalOutboxKafkaTemplateChecker` | the template is transactional (`transaction-id-prefix` is set)        | -                                             |
| `serializerOutboxKafkaTemplateChecker`   | the value serializer is not `StringSerializer`, or its class cannot be loaded | -                                     |
| `acksOutboxKafkaTemplateChecker`         | `acks=0`, unless `oncebox.outbox.sender.fail-on-unsafe-acks: false`   | `acks=1`; `acks=0` with the flag set to `false` |
| `idempotenceOutboxKafkaTemplateChecker`  | -                                                                     | `enable.idempotence` is explicitly `false`    |

- **Transactional template.** The outbox sends outside a Kafka transaction, so every send through a transactional
  template would fail and every event would end up in the DLQ.
- **Value serializer.** The payload is already a JSON string; any other serializer encodes it again and consumers
  cannot read it. A serializer instance given to the producer factory wins over the class in the configuration, as in
  the producer itself. When no serializer is set at all, the check leaves it to Kafka.
- **`acks`.** Not set (the client default is `all`), `all` and `-1` pass quietly.
- **Idempotence.** Not set means on, the client default since kafka-clients 3.0.

If the application's `KafkaTemplate` is transactional or serializes values as JSON, give the outbox a separate
`KafkaTemplate<String, String>` and name it in `oncebox.outbox.sender.bean-name`:

```java
@Bean
KafkaTemplate<String, String> outboxKafkaTemplate(KafkaProperties properties, SslBundles sslBundles) {
    Map<String, Object> configs = properties.buildProducerProperties(sslBundles);
    configs.remove(ProducerConfig.TRANSACTIONAL_ID_CONFIG);
    configs.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
    configs.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
    return new KafkaTemplate<>(new DefaultKafkaProducerFactory<>(configs));
}
```

:::caution This bean switches off Spring Boot's own `KafkaTemplate`
Spring Boot creates its `KafkaTemplate` only when the context has none. Once `outboxKafkaTemplate` is declared, the
application's transactional or JSON template is no longer created, and code that injects a `KafkaTemplate` by type
gets the outbox one. Declare the application's template as well and mark it `@Primary`:

```java
@Bean
@Primary
KafkaTemplate<?, ?> kafkaTemplate(ProducerFactory<Object, Object> producerFactory) {
    return new KafkaTemplate<>(producerFactory);
}
```

The producer factory is still Spring Boot's, built from `spring.kafka.producer.*`. Settings Spring Boot applies to its
own template, such as `spring.kafka.template.default-topic` or a `RecordMessageConverter` bean, have to be applied
here by hand.
:::

#### Replacing a check

Every check is a bean of `OutboxKafkaTemplateChecker`:

```java
@FunctionalInterface
public interface OutboxKafkaTemplateChecker {
    void check(String beanName, KafkaTemplate<?, ?> kafkaTemplate);
}
```

- A bean with the name of a built-in check replaces it; one that does nothing switches the check off. Without an
  `@Order` the replacement runs after the built-in checks, not in the place of the one it replaced.
- A check of your own runs after the built-in ones unless its `@Order` says otherwise. Throw from it to stop the
  context.
- The checks run only for the built-in sender; with your own `OutboxSender` none of them runs.

```java
@Bean
OutboxKafkaTemplateChecker idempotenceOutboxKafkaTemplateChecker() {
    return (beanName, template) -> { };     // switched off
}
```

The checks read `getConfigurationProperties()` and `getValueSerializer()` of the producer factory. A custom
`ProducerFactory` that does not implement them returns an empty map and `null`, so the checks see nothing and let the
template through.

Keep `emergency-timeout` at or above the producer's `delivery.timeout.ms` (default `120s`). A shorter timeout marks
events as failed while the producer may still deliver them, which produces duplicates.

## RabbitMQ

- The message is published to the event's `topic` as the exchange, with the **event type as the routing key**.
- Messages are persistent (`deliveryMode=2`).
- The sender enables publisher confirms on the channel itself; an event is acknowledged by a broker `ack` and failed
  by a `nack`.
- If the channel closes in the middle of a batch, the events without a confirm fail at once instead of waiting for
  `emergency-timeout`.

### Routing

Messages are published with the `mandatory` flag on. An event that the exchange cannot route - there is no binding
for its event type - is returned by the broker and marked failed. It is retried like any other failure and, once its
retries are exhausted, moves to the [DLQ](dlq.mdx).

:::warning Bind every event type
A missing binding is not a silent loss: it shows up as failed sends and as DLQ entries. The events are still not
delivered, though, so declare a binding for every event type before publishing it.
:::

The `mandatory` setting of the `RabbitTemplate` does not matter: the sender sets the flag on every publish itself.

### Broker alarms

When RabbitMQ runs low on memory or disk, it blocks the publishing connection (`connection.blocked`) and stops reading
from it until the alarm clears.

- **While the connection is blocked**, the outbox loads no batches. The events stay `PENDING` and spend no retries. A
  batch loaded just before the block is put back to `PENDING` with its retry count and next retry time unchanged.
- **A batch already being sent** when the block arrives stops waiting for confirms at once. Its events without a
  confirm are marked failed and retried: it is unknown whether the broker received them, so they spend one attempt
  and may be delivered twice.
- **Once the alarm clears**, polling goes on as usual.

:::caution Known limitation
If the TCP buffers fill up before the block notification arrives, publishing itself waits until the alarm clears.
`emergency-timeout` does not cover this wait, and the thread stays busy. Stuck recovery may return the batch
meanwhile, and it is then sent twice. No event is lost.
:::

To keep such a wait shorter than the stuck threshold, set `spring.rabbitmq.channel-rpc-timeout` below
`oncebox.outbox.stuck-recovery.max-batch-processing-time`:

```yaml
spring:
  rabbitmq:
    channel-rpc-timeout: 60s
```

Lowering the channel timeout is the first choice, since it also frees the thread sooner, but it applies to every RPC
of that connection, not only to the outbox. Raising `max-batch-processing-time` instead only avoids the early
recovery, and the events of a crashed instance then wait longer. The starter logs a warning at startup when the
channel timeout is not below the stuck threshold; with the defaults (no change to the client's 10 minutes against
`300s`) it is always logged, see [Troubleshooting](../troubleshooting.md#channel-rpc-timeout-not-below-the-stuck-threshold).

## Consumer acknowledgement

The inbox relies on the broker redelivering an event that was not processed. The default listener settings already
acknowledge a message only after the handler returns; a few settings break that.

**Apache Kafka.** The default `AckMode` (`BATCH`) commits offsets after the listener returns, so manual acks are not
needed.

- The default `DefaultErrorHandler` retries a failing record a few times, then logs it and commits its offset, so the
  event is lost. To keep such events, configure a recoverer, for example a `DeadLetterPublishingRecoverer`.
- `enable.auto.commit=true` loses nothing, but offsets are committed on a timer rather than after a batch, so more
  events are redelivered after a crash, and the container's ack mode is ignored. Spring Kafka disables it unless set
  explicitly; the starter logs a warning when it is on.

**RabbitMQ.** The default `AUTO` acknowledge mode acknowledges after the listener returns and requeues the message when
it throws. `defaultRequeueRejected=false` without a dead letter exchange drops a failed message.


## Custom sender

To publish somewhere else, provide your own `OutboxSender`:

```java
public interface OutboxSender {
    SenderResult sendEvents(String topic, List<OutboxEvent> events);

    default boolean isAvailable() {
        return true;
    }
}
```

`SenderResult` holds the ids that were acknowledged and the ids that failed. Return an id as processed only after the
destination has durably accepted the event. Ids in neither set stay `IN_PROCESS` and are returned to `PENDING` by
[stuck event recovery](processing.mdx#stuck-event-recovery).

`isAvailable()` is asked before every batch is loaded. While it returns `false`, no batch is loaded, and the events
stay `PENDING` without spending retries - the RabbitMQ sender uses it for [broker alarms](#broker-alarms). It is
called on every poll, so it must answer without a call to the broker. A sender that wraps another one must delegate
it.

Any `OutboxSender` bean of the application replaces the built-in one, wherever it is declared - a `@Component`, a
`@Bean` in any configuration class, the main class included.

`oncebox.outbox.sender.type` is still required: the starter fails to start without it, even with a custom sender.
