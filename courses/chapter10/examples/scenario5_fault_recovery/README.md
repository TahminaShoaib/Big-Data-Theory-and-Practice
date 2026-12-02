# Scenario 5: Failure Recovery Demonstration

## Learning Objectives

Demonstrate Kafka's high availability and failure recovery mechanisms, including replica synchronization, leader election, and consumer rebalancing.

## Core Concepts

- Replication
- ISR (In-Sync Replicas)
- Leader Election
- Consumer Rebalancing (Rebalance)
- Failover

## Example Overview

This example demonstrates how to:

1. Create a topic with multiple replicas.
2. Simulate a broker failure.
3. Observe automatic leader failover.
4. Demonstrate consumer failure recovery.
5. Verify that no data is lost.

## Execution Steps

### 1. Start ZooKeeper and Kafka

Ensure that the Docker-containerized ZooKeeper and Kafka services have been started according to the instructions in the main README.

### 2. Run the failure recovery demonstration

```bash
python3 fault_recovery_demo.py
```

## Environment Adaptation Notes

Because a single-node Docker container environment is used, the following adaptations have been made to this example:

- **The replication factor has been adjusted to 1** (originally designed as 2).
- **The min.insync.replicas configuration has been removed**.
- **The focus is on demonstrating fundamental failure recovery concepts**.

## Demonstration Procedure

1. Create a test topic with a single replica.
2. Start the producer and consumer threads.
3. Simulate a network partition or service interruption.
4. Observe the consumer reconnecting and resuming consumption.
5. Verify the continuity of message processing.

## Expected Output

During normal operation:

```text
Producer sends message: Message 1 -> Partition 0
Consumer receives message: Message 1 from Partition 0
```

Recovery after a simulated failure:

```text
Simulating network interruption...
Consumer disconnected
Consumer successfully reconnected
Resuming consumption: Message 2 from Partition 0
```

## Recommendations for a Multi-Broker Environment

For a complete demonstration of high availability, a multi-node Kafka cluster environment is recommended.
