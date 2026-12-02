# Scenario 2: Consumer Group Load Balancing

## Learning Objectives

Demonstrate Kafka's consumer group mechanism, showing how multiple consumers work together to distribute the partition consumption workload.

## Core Concepts

- Consumer Group
- Partition Rebalancing (Rebalance)
- Consumer Coordinator
- Load Balancing

## Example Overview

This example demonstrates how to:

1. Create multiple consumers that join the same consumer group.
2. Observe the automatic assignment of partitions among consumers.
3. Demonstrate the rebalancing process when consumers dynamically join or leave the group.

## Execution Steps

### 1. Start ZooKeeper and Kafka

Ensure that the Docker-containerized ZooKeeper and Kafka services have been started according to the instructions in the main README.

### 2. Run the producer script

```bash
python3 group_producer.py
```

### 3. Start multiple consumer instances

Open multiple terminal windows and run the following commands separately:

Terminal 1:

```bash
python3 group_consumer.py --consumer-id consumer1
```

Terminal 2:

```bash
python3 group_consumer.py --consumer-id consumer2
```

Terminal 3:

```bash
python3 group_consumer.py --consumer-id consumer3
```

### 4. Observe load balancing

- Observe the partitions assigned to each consumer.
- Try shutting down one consumer and observe the rebalancing process.
- Observe the reassignment of partitions when a new consumer joins.

## Expected Output

Example consumer output:

```text
Consumer consumer1 assigned to partitions: [0, 1]
Consumer consumer2 assigned to partitions: [2, 3]
Consumer consumer3 assigned to partitions: [4]
```

When consumer3 leaves:

```text
Consumer consumer1 reassigned to partitions: [0, 1, 4]
Consumer consumer2 reassigned to partitions: [2, 3]
```
