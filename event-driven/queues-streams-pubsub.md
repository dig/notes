---
title: Queues, Streams, Pub/sub
date: 2026-11-26
---

# Queues, Streams, Pub/sub

Event-driven architecture is a must know for system thinkers. You can:

- Process tasks asynchronously
- Build reliable systems
- Decouple producers from consumers

You can achieve this with queues, streams, and pub/sub. At first, these may look similar, but each solves different set of problems. 

Let's explore some quick facts about each one:

## Queues

![Producer sending messages into a FIFO queue for processing by consumers.](./event-driven-queues-diagram.png)

- Queues typically operate in a first-in-first-out order.

- Producers are able to push messages into the queue and consumers consume the message to process them.

- Messages are acknowledged on consume and deleted after processing has completed.

- Queues can have many producers and have many consumers. Only one consumer can process each message at a time.

The distribution of work across multiple consumers and message durability by design are two of the main reasons to use a queue.

Examples of queuing services include [AWS SQS](https://aws.amazon.com/sqs/) and [RabbitMQ](https://www.rabbitmq.com/).

## Streams

![Producer sending messages into a stream for processing by consumers.](./event-driven-stream-diagram.png)

- Streams process messages soon as they happen. They are continous flow of data that are collected and processed by consumers in real-time.

- Messages on streams are not deleted once processed, instead they are stored for a specific retention period.

- Consumers read messages in the stream and keep track of the position they processed up to. This is called checkpointing.

- Consumers are also able to read messages from a particular point in time, therefore possible to replay old messages.

- Typically, messages in streams are ordered within individual partitions or shards. For example, with [AWS Kinesis](https://aws.amazon.com/kinesis/), a stream can have many shards. Messages are distributed to shards based on the partition key and each shard guarantees ordering with other messages in the shard.

The ability to replay historical messages and allow multiple consumers to independently process the same messages are two of the main reasons to use a stream.

Some examples of streams include [AWS Kinesis](https://aws.amazon.com/kinesis/) and [Apache Kafka](https://kafka.apache.org/).

## Pub/sub

![Publisher sending messages into a pub/sub for processing by subscribers.](./event-driven-pubsub-diagram.png)

- Publishers can broadcast messages to many consumers at once. Each consumer gets their own copy of the message.

- It operates on a push model, where messages are often pushed to consumers.

- Consumers can be flexible. They can subscribe and unsubscribe at any time.

- There are two types of pub/sub subscribers; durable and non-durable. 
  - Durable allows reconnecting subscribers to receive messages they may have missed while they were offline. 
  - Non-durable, example is [Redis Pub/sub](https://redis.io/docs/latest/develop/pubsub/), does not allow subscribers to catch up on messages missed. Messages are dropped soon as the current connected subscribers have received the message.

The ability to broadcast messages to multiple subscribers and decouple publishers from subscribers are two of the main reasons to use pub/sub.

Examples of pub/sub include [Redis Pub/sub](https://redis.io/docs/latest/develop/pubsub/) and [AWS SNS](https://aws.amazon.com/sns/).

## Choosing the right one

The decision between queues, streams, and pub/sub depends on your system requirements:

- If you need to distribute work across consumers; queues
- For broadcasting messages across independent subscribers; pub/sub
- For high throughput real-time processing, retaining messages for replayability; streams

## Additional design considerations

When building systems using these patterns, we also need to understand and consider delivery guarantees, ordering, idempotency, failure handling, and observability. 

I'll go over these in a future note.