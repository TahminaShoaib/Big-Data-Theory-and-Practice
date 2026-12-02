# Scenario 4: Kafka Streams Processing

## Learning Objectives

Demonstrate the stream processing capabilities of Kafka Streams, illustrating real-time data transformation and processing pipelines.

## Core Concepts

- Stream Processing
- KStream and KTable
- State Store
- Windowing
- Aggregation

## Example Overview

This example demonstrates how to:

1. Create a simple stream processing application.
2. Perform real-time data transformation and filtering.
3. Use windows for time-based aggregation.
4. Maintain processing state.

## Execution Steps

### 1. Start ZooKeeper and Kafka

Ensure that the Docker-containerized ZooKeeper and Kafka services have been started according to the instructions in the main README.

### 2. Run the data generator

```bash
python3 data_generator.py
```

### 3. Start the simple stream processor

```bash
python3 simple_stream_processor.py
```

### 4. Observe the processing results

The data generator continuously produces user event data, while the stream processor processes the data in real time and outputs statistical results.

## Implementation Notes

Because the original Kafka Streams Java/Python implementation has environment dependency issues, this example provides a simplified stream processor:

- `simple_stream_processor.py`: Simple stream processing logic implemented using basic Kafka consumers and producers.
- Demonstrates fundamental stream processing concepts: real-time consumption, state maintenance, and result output.

## Processing Logic

1. Consume user behavior data from the `user-events` topic.
2. Calculate the number of purchases and the total purchase amount for each user.
3. Output the statistical results to the `user-purchase-stats` topic.
4. Simultaneously display the processing results in the console.

## Expected Output

Data generator output:

```text
Generated user event: user1 purchased product A, amount 100
Generated user event: user2 viewed product B
Generated user event: user1 purchased product C, amount 200
```

Stream processor output:

```text
Processing statistics: user1 purchase count=1 total amount=100
Processing statistics: user1 purchase count=2 total amount=300
```
