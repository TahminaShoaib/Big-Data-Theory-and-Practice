# Kafka Teaching Examples

This directory contains practical Kafka teaching examples covering demonstrations of core concepts and typical application scenarios. All examples have been validated using Docker containerization.

## 1. Directory Structure

```bash
examples/
├── README.md                 # Documentation
├── startup_scripts/          # Startup scripts
│   ├── docker_start_zk.sh   # ZooKeeper Docker startup script
│   ├── docker_start_kafka.sh # Single-node Kafka Docker startup script
│   ├── docker_start_multibroker.sh # Multi-node Kafka Docker startup script
│   ├── docker_stop_all.sh   # Script to stop all Docker services
│   ├── docker_stop_multibroker.sh # Script to stop the multi-node cluster
│   └── multibroker_tools.sh # Utilities for multi-broker environments
├── scenario1_partition_aware/ # Scenario 1: Partition-aware production and consumption
├── scenario2_consumer_group/ # Scenario 2: Consumer group load balancing
├── scenario3_exactly_once/   # Scenario 3: Exactly-once semantics
│   └── transactional_multibroker_test.py # Multi-broker transaction test
├── scenario4_kafka_streams/  # Scenario 4: Kafka Streams processing
└── scenario5_fault_recovery/ # Scenario 5: Failure recovery demonstration
    └── fault_recovery_multibroker.py # Multi-broker failure recovery demonstration
```

## 2. Usage Instructions

### 2.1 Start the ZooKeeper and Kafka Services

```bash
cd startup_scripts/
chmod +x *.sh
./docker_start_zk.sh
./docker_start_kafka.sh
```

### 2.2 Run the Teaching Examples

Run the following scenarios in sequence:

1. **Partition-Aware Production and Consumption** - `scenario1_partition_aware/`
2. **Consumer Group Load Balancing** - `scenario2_consumer_group/`
3. **Exactly-Once Semantics** - `scenario3_exactly_once/`
4. **Kafka Streams Processing** - `scenario4_kafka_streams/`
5. **Failure Recovery Demonstration** - `scenario5_fault_recovery/`

### 2.3 Stop the Services

```bash
./docker_stop_all.sh
```

---

## 3. Environment Requirements

- Docker Desktop or Docker Engine
- Python 3.6+
- kafka-python library (`pip3 install --break-system-packages kafka-python`)

## 4. Important Notes

1. Single-broker environment limitations: Because a single-node Docker container is used, certain advanced features (such as full transactional semantics) may be limited.
2. Python dependencies: The kafka-python library must be installed. Using a virtual environment is recommended.
3. Port availability: Ensure that local ports 2181 (ZooKeeper) and 9092 (Kafka) are not in use.

## 5. Multi-Broker Cluster Environment (Advanced Features)

A multi-broker cluster configuration is provided for scenarios requiring full Kafka functionality (transactions, high availability, replication, etc.).

### 5.1 Start the Multi-Broker Cluster

```bash
cd startup_scripts/
chmod +x *.sh
./docker_start_multibroker.sh
```

### 5.2 Multi-Broker Cluster Information

- **Broker 1**: localhost:9092
- **Broker 2**: localhost:9093
- **Broker 3**: localhost:9094
- **ZooKeeper**: localhost:2181

### 5.3 Dedicated Multi-Broker Utilities

```bash
# Create a topic with multiple replicas
./multibroker_tools.sh create-topic my-topic 3 3

# List all topics
./multibroker_tools.sh list-topics

# View topic details
./multibroker_tools.sh describe-topic my-topic

# Test transactional functionality
./multibroker_tools.sh test-transactions
```

### 5.4 Dedicated Multi-Broker Examples

1. **Complete Transaction Test**: `scenario3_exactly_once/transactional_multibroker_test.py`
2. **Actual Failure Recovery**: `scenario5_fault_recovery/fault_recovery_multibroker.py`

### 5.5 Stop the Multi-Broker Cluster

```bash
./docker_stop_multibroker.sh
```

### 5.6 Advantages of the Multi-Broker Environment

- ✅ Full support for transactional semantics
- ✅ Actual replication and high availability
- ✅ Automatic leader election and failover
- ✅ Production-grade configurations and best practices
