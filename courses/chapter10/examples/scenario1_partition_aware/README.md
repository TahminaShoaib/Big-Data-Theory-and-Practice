# Scenario 1: Partition-Aware Message Production and Consumption

## Learning Objectives

Demonstrate Kafka's partitioning mechanism, showing how messages are routed to specific partitions according to their keys and how consumers consume messages from specific partitions.

## Core Concepts

- Partition
- Message Key
- Partitioner
- Consumer Assignment

## Example Overview

This example demonstrates how to:

1. Send messages with specific keys to designated partitions.
2. Examine the distribution of messages across partitions.
3. Subscribe consumers to specific partitions for consumption.

## Execution Steps

### 1. Start ZooKeeper and Kafka

Ensure that the Docker-containerized ZooKeeper and Kafka services have been started according to the instructions in the main README.

### 2. Run the producer script

```bash
python3 partition_producer.py
```

### 3. Run the consumer script

```bash
python3 partition_consumer.py
```

### 4. Observe the output

- The producer sends messages with different keys to different partitions.
- The consumer displays the partition from which each message was received.
- Messages with the same key are always routed to the same partition.

## Expected Output

Example producer output:

```text
Sending message: key=user1, value=message1 -> Partition 1
Sending message: key=user2, value=message2 -> Partition 2
Sending message: key=user1, value=message3 -> Partition 1
```

Example consumer output:

```text
Partition 1: Received message key=user1, value=message1
Partition 2: Received message key=user2, value=message2
Partition 1: Received message key=user1, value=message3
```
