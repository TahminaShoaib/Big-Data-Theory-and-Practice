# Spark 3.5.x Standalone Demo

## 1. Project Overview

This demonstration project is based on Apache Spark 3.5.1 in Standalone mode and implements all the features of the Spark Shell quick-start experience.

**Features**:

- ✅ RDD creation and basic operations
- ✅ WordCount text processing
- ✅ Data caching performance demonstration
- ✅ RDD lineage inspection
- ✅ Storage level demonstration
- ✅ Standalone cluster deployment
- ✅ Docker containerized execution

---

## 2. Technical Architecture

### 2.1 Technology Stack

- **Spark Version**: 3.5.1
- **Scala Version**: 2.13.12
- **Execution mode**: Standalone
- **Container**: Docker + bitnami/spark:3.5.1

### 2.2 Project Structure

```text
spark-3.5-demo/
├── src/main/scala/SparkShellDemo.scala  # Main Scala program
├── scripts/
│   ├── start-spark-standalone.sh      # Start the Spark cluster
│   ├── stop-spark-standalone.sh       # Stop the Spark cluster
│   ├── run-demo.sh                    # Run the complete demo
│   ├── run-scala-demo.sh              # Run the Scala demo
│   ├── run-local.sh                   # Run locally (without a cluster)
│   └── build.sh                       # Project build script
├── data/                              # Data directory
├── build.sbt                          # SBT build configuration
└── README.md                          # Project documentation
```

### 2.3 Spark Cluster Information

- **Master Web UI**: <http://localhost:8080>
- **Master URL**: `spark://localhost:7077`
- **Worker configuration**: 2 cores, 2GB memory
- **Network mode**: host mode (containers directly use the host network stack)

---

## 3. Quick Start

### 3.1 Prerequisites

- Docker
- sbt (Scala Build Tool)
- Java 8+ (Java 8 or 11 is recommended; Java 17 has compatibility issues in local mode)

### 3.2 Build the Project

```bash
# Build the project (generate a JAR file)
./scripts/build.sh

# Generated JAR file: target/scala-2.13/spark-3-5-demo_2.13-1.0.jar
```

### 3.3 Run the Demo in Containers

```bash
# Start the Spark Standalone cluster
./scripts/start-spark-standalone.sh

# View cluster status
open http://localhost:8080

# Run the Scala demo (submit it to the cluster)
./scripts/run-scala-demo.sh

# Alternatively, run the complete demo (including cluster startup, build, and execution)
./scripts/run-demo.sh

# Stop the Spark cluster
./scripts/stop-spark-standalone.sh
```

### 3.4 Local Development and Testing

Use sbt run to execute the program directly in the local JVM for code development and debugging.

```bash
# Run in local mode (note: Java 17 has compatibility issues)
./scripts/run-local.sh
```

---

## 4. Detailed Feature Descriptions

Source code: [SparkShellDemo.scala](src/main/scala/SparkShellDemo.scala)

### 4.1 RDD Creation and Operations

- Create a numeric RDD
- Filter even numbers
- Calculate squares
- Perform statistical operations

### 4.2 WordCount Text Processing

- Read text files
- Tokenize text and count word frequencies
- Sort and display results

### 4.3 Data Caching Performance Demonstration

- Simulate time-consuming operations
- Compare performance before and after caching
- Demonstrate the effects of caching

### 4.4 RDD Lineage

- Inspect the RDD transformation chain
- Analyze dependencies
- Understand Spark execution plans

### 4.5 Storage Level Demonstration

- MEMORY_AND_DISK_2 storage level
- OFF_HEAP storage level
- Explanation of the configurations for different storage levels

---

## 5. Development Guide

### 5.1 Introduction to sbt (Scala Build Tool)

sbt (Scala Build Tool) is a widely used build tool in the Scala ecosystem. Designed specifically for Scala projects, it provides powerful dependency management, incremental compilation, and a rich plugin ecosystem.

#### 5.1.1 Main Features

- **Incremental compilation**: Intelligently detects code changes and recompiles only affected portions, substantially improving compilation speed
- **Interactive shell**: Provides an interactive command-line interface supporting real-time execution of build commands and code tests
- **Dependency management**: Automatically resolves and downloads project dependencies, supporting Maven and Ivy repositories
- **Plugin ecosystem**: Extensive plugin support extends build functionality (such as code formatting and static analysis)
- **Parallel execution**: Supports parallel task execution to optimize build performance

#### 5.1.2 Common Commands

```bash
# Compile the project
sbt compile

# Run tests
sbt test

# Package the project (generate a JAR)
sbt package

# Clean compilation artifacts
sbt clean

# Run the main program
sbt run

# Enter the interactive shell
sbt

# View project information
sbt about

# Display the project dependency tree
sbt dependencyTree
```

#### 5.1.3 Project Configuration

Project configuration is primarily defined in the `build.sbt` file, including:

- Scala version settings
- Project dependency declarations
- Compiler options
- Task and setting definitions

#### 5.1.4 Advantages in Spark Projects

1. **Native Scala support**: Provides optimal support for Scala language features
2. **Spark integration**: Integrates seamlessly with the Spark framework, simplifying dependency management
3. **Development efficiency**: Incremental compilation and hot reloading improve the development experience
4. **Community support**: Extensive Spark-related plugins and templates

### 5.2 Development Instructions

#### 5.2.1 Rebuild After Modifying Code

```bash
# Clean and rebuild
sbt clean assembly

# Compile only
sbt compile
```

#### 5.2.2 View the Spark Web UI

Visit <http://localhost:8080> to view:

- Cluster node status
- Running applications
- Statistics on completed tasks
- Environment configuration information

---

## References

- [Official Apache Spark Documentation](https://spark.apache.org/docs/3.5.1/)
- [Spark Programming Guide](https://spark.apache.org/docs/3.5.1/rdd-programming-guide.html)
- [Spark Configuration](https://spark.apache.org/docs/3.5.1/configuration.html)
