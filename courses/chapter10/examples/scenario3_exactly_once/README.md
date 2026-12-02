# Scenario 3: Exactly-Once Semantics

## Learning Objectives

Demonstrate Kafka's implementation of exactly-once semantics, including transactional message production and consumption.

## Core Concepts

- Exactly-Once Semantics (EOS)
- Transactions
- Idempotent Producer
- Transactional Consumer Offset Commits

## Example Overview

This example demonstrates how to:

1. Configure an idempotent producer to prevent duplicate messages.
2. Use transactions to ensure the atomicity of message production and consumption.
3. Handle transactional commits of consumer offsets.
4. Demonstrate exactly-once message processing during failure recovery.

## Execution Steps

### 1. Start ZooKeeper and Kafka

Ensure that the Docker-containerized ZooKeeper and Kafka services have been started according to the instructions in the main README.

### 2. Run the transactional producer

```bash
python3 transactional_producer.py
```

### 3. Run the transactional consumer

```bash
python3 transactional_consumer.py
```

## Important Notes

⚠️ **Single-broker environment limitations**:
Because a single-node Docker container environment is used, Kafka's full transactional semantics may be limited.
Transactional functionality is more complete in an actual multi-broker cluster.

### Expected Behavior

- The producer attempts to initialize its transactional state.
- Timeout limitations may occur in a single-broker environment.
- Nevertheless, the fundamental concepts and configurations associated with transactions can still be demonstrated.

## Recommendations for a Multi-Broker Environment

For a complete demonstration of transactional semantics, a multi-node Kafka cluster environment is recommended.
