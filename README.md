# Mule Kafka Batch Listener

A small MuleSoft application that reads messages from Apache Kafka in batches. It has two flows that do the same work and differ only in how they commit offsets: one with `ackMode="AUTO"`, one with `ackMode="MANUAL"`.

An offset is the position of a record in a Kafka partition. To commit an offset means to tell Kafka that the consumer group has finished with all records before it.

## Flows

Everything is in [`poc-kafka-batch-listener.xml`](src/main/mule/poc-kafka-batch-listener.xml).

| Flow | Topic | Consumer group | `ackMode` |
|---|---|---|---|
| `auto-commit` | `batch-topic-1` | `poc-batch-auto-commit` | `AUTO` |
| `manual-commit` | `batch-topic-2` | `poc-batch-manual-commit` | `MANUAL`, with a `kafka:commit` at the end of the flow |

Both flows call `logging-subflow`. It logs the batch size, the partition and offset of each record, and the commit key of the batch. The payload of the batch listener is an array. Each item has its own `payload` and `attributes`, and the commit key for the whole batch is in `attributes.consumerCommitKey` of the event.

## AUTO and MANUAL

| Situation | `AUTO` | `MANUAL` |
|---|---|---|
| The flow ends without an error | The connector commits the batch | Your `kafka:commit` has committed the batch |
| An error leaves the flow | Nothing is committed, the whole batch is read again | `kafka:commit` did not run, so nothing is committed |
| The application stops before the commit | The whole batch is read again after the restart | The same |

In both modes a crash before the commit does not lose messages. It creates duplicates, because records that were already processed are read again. This is called at-least-once delivery.

`MANUAL` lets you choose the moment of the commit. It does not give exactly-once processing: the application can still stop after it processed the batch and before `kafka:commit`. If a duplicate is a problem, make the processing idempotent, which means that processing the same record twice has the same result as processing it once. For example, store the topic, partition and offset, or a business ID, together with the result, and skip a record that is already there.

Use `AUTO` if the work is finished when the flow ends. Use `MANUAL` if you need to commit at another point in the flow. Every path of a `MANUAL` flow must then reach `kafka:commit`, including the error handlers.

A record that always fails blocks its batch, because the batch is read again and again. A real application should catch the error for each record, publish the record to a dead letter topic and continue with the others. This demo has no error handling.

## Consumer group and first start

Both consumer configurations set two attributes that are easy to miss:

- `groupId`: Kafka stores committed offsets per consumer group. Without `groupId`, the connector creates a group with a random name at every start. The committed offsets are then never used again, in either mode.
- `autoOffsetReset="EARLIEST"`: a group without a valid committed offset starts at the beginning of the topic. With the connector default, `LATEST`, it starts at the end and skips the records that are already there.

You can see the effect of the commit when you stop the application, send a few messages and start it again: it continues with the new messages. To look at the offsets:

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9094 --describe --group poc-batch-auto-commit
kafka-consumer-groups.sh --bootstrap-server localhost:9094 --describe --group poc-batch-manual-commit
```

## Batch size

| Setting | Value | Where it applies |
|---|---|---|
| `recordLimit` | 20 | Consumer: the largest number of records in one batch |
| `fetchMinimumSize` | 10 KB | Broker: wait until this much data is available |
| `fetchMaximumWaitTimeout` | 10 seconds | Broker: or answer after this time with what it has |

The broker looks at the size of the data, not at the number of records. `recordLimit` is applied later, when the consumer splits the received data into batches. These results were measured with the Kafka 4.1.1 client and broker and the settings above, on an idle topic with one partition:

| Sent | Result |
|---|---|
| 100 records of 1 KB | At once, in batches of up to 20 |
| 3 records of 5 KB | At once, one batch of 3 |
| 5 records of 1 KB | After the wait time, one batch of 5 |
| 20 records of 10 bytes | After the wait time, one batch of 20: the record limit is reached, but 10 KB is not |

If no records arrive, the flow does not start. For lower latency, reduce `fetchMinimumSize` or `fetchMaximumWaitTimeout`. For larger batches, increase them together with `recordLimit`.

`isolationLevel="READ_COMMITTED"` hides records of Kafka transactions that were aborted or are still open. It has nothing to do with the offset commit described above.

## Run it

You need Mule Runtime 4.9.0 or later, Java 17, Maven and a Kafka broker on `127.0.0.1:9094`. The address and the topics are set in the two `kafka:consumer-config` elements.

1. Create the topics:
   ```bash
   kafka-topics.sh --create --topic batch-topic-1 --bootstrap-server localhost:9094
   kafka-topics.sh --create --topic batch-topic-2 --bootstrap-server localhost:9094
   ```
2. Import the project into Anypoint Studio and run it, or build it with `mvn clean package` and deploy the application to a runtime.
3. Send messages, one per line:
   ```bash
   kafka-console-producer.sh --topic batch-topic-1 --bootstrap-server localhost:9094
   kafka-console-producer.sh --topic batch-topic-2 --bootstrap-server localhost:9094
   ```
4. Look at the application log. Small messages can take up to 10 seconds to appear, see [Batch size](#batch-size):
   ```
   ======================================
   A new batch of 5 elements
   partition number: 0, offset: 100, msg commitKey: [commit-key]
   partition number: 0, offset: 101, msg commitKey: [commit-key]
   ...
   batch commitKey: [batch-commit-key]
   ```

## Documentation

- [MuleSoft Kafka connector](https://docs.mulesoft.com/kafka-connector/latest/)
- [Apache Kafka](https://kafka.apache.org/documentation/)

## License

This project is licensed under the [MIT License](LICENSE).
