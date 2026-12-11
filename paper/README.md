# Classic Research Papers

This document collects foundational research papers in big data theory and practice, organized chronologically and covering distributed storage, computing frameworks, database systems, and related core technologies.

## 1. Paper Overview

| Year | Technology/System | Paper title | Technical domain |
|------|-----------|----------|----------|
| 2003 | **GFS** | `The Google File System` | [Distributed file system](./gfs-sosp2003.pdf) |
| 2004 | **MapReduce** | `MapReduce: Simplified Data Processing on Large Clusters` | [Distributed computing framework](./Dean%20and%20Ghemawat%20-%202008%20-%20MapReduce%20simplified%20data%20processing%20on%20large%20clu.pdf) |
| 2006 | **Bigtable** | `Bigtable: A Distributed Storage System for Structured Data` | [Distributed database](./Chang%20et%20al.%20-%202008%20-%20Bigtable%20A%20Distributed%20Storage%20System%20for%20Structu.pdf) |
| 2006 | **Chubby** | `The Chubby lock service for loosely-coupled distributed systems` | [Distributed lock service](./Burrows%20-%202006%20-%20The%20Chubby%20lock%20service%20for%20loosely-coupled%20distributed%20systems.pdf) |
| 2007 | **Thrift** | `Thrift: Scalable cross-language services implementation` | [RPC framework](./Slee%20et%20al.%20-%20Thrift%20Scalable%20Cross-Language%20Services%20Implementation.pdf) |
| 2008 | **Hive** | `Hive: A warehousing solution over a map-reduce framework` | [Data warehouse](./Thusoo%20et%20al.%20-%202009%20-%20Hive%20a%20warehousing%20solution%20over%20a%20map-reduce%20framework.pdf) |
| 2010 | **Dremel** | `Dremel: Interactive analysis of web-scale datasets` | [Interactive query engine](./Melnik%20et%20al.%20-%20Dremel%20Interactive%20Analysis%20of%20Web-Scale%20Datasets.pdf) |
| 2010 | **Spark** | `Spark: Cluster computing with working sets` | [In-memory computing framework](./Zaharia%20et%20al.%20-%20Spark%20Cluster%20Computing%20with%20Working%20Sets.pdf) |
| 2010 | **S4** | `S4: Distributed stream computing platform` | [Stream computing platform](./Neumeyer%20et%20al.%20-%202010%20-%20S4%20Distributed%20Stream%20Computing%20Platform.pdf) |
| 2011 | **Megastore** | `Megastore: Providing scalable, highly available storage for interactive services` | [Distributed storage](./Baker%20et%20al.%20-%20Megastore%20Providing%20Scalable%2C%20Highly%20Available%20Storage%20for%20Interactive%20Services.pdf) |
| 2011 | **Kafka** | `Kafka: A distributed messaging system for log processing` | [Message queuing system](./Kreps%20et%20al.%20-%20Kafka%20a%20Distributed%20Messaging%20System%20for%20Log%20Processing.pdf) |
| 2012 | **Spanner** | `Spanner: Google's globally distributed database` | [Globally distributed database](./Corbett%20et%20al.%20-%20Spanner%20Google%E2%80%99s%20Globally-Distributed%20Database.pdf) |
| 2014 | **Storm** | `Storm@Twitter` | [Real-time stream processing](./Toshniwal%20et%20al.%20-%202014%20-%20Storm%40twitter.pdf) |
| 2014 | **Raft** | `In search of an understandable consensus algorithm` | [Distributed consensus algorithm](./Ongaro%20and%20Ousterhout%20-%20In%20Search%20of%20an%20Understandable%20Consensus%20Algorithm.pdf) |
| 2015 | **Dataflow** | `The dataflow model: A practical approach to balancing correctness, latency, and cost in massive-scale, unbounded, out-of-order data processing` | [Stream processing model](./Akidau%20et%20al.%20-%202015%20-%20The%20dataflow%20model%20a%20practical%20approach%20to%20balancing%20correctness%2C%20latency%2C%20and%20cost%20in%20massive-scal.pdf) |
| 2018 | **PolarFS** | `PolarFS: an ultra-low latency and failure resilient distributed file system for shared storage cloud database` | [Cloud-native file system](./Cao%20et%20al.%20-%202018%20-%20PolarFS%20an%20ultra-low%20latency%20and%20failure%20resilien.pdf) |
| 2020 | **Delta Lake** | `Delta lake: high-performance ACID table storage over cloud object stores` | [Data lake storage](./Armbrust%20et%20al.%20-%202020%20-%20Delta%20lake%20high-performance%20ACID%20table%20storage%20ov.pdf) |
| 2021 | **Lakehouse** | `Lakehouse: A New Generation of Open Platforms for AI and Data Analytics` | [Lakehouse architecture](./Armbrust%20et%20al.%20-%202021%20-%20Lakehouse%20A%20New%20Generation%20of%20Open%20Platforms%20that.pdf) |
| 2023 | **HTAP survey** | `A Survey of Key HTAP Database Technologies` | [Hybrid transactional and analytical processing](./Zhang%20Chao%2C%20Li%20Guoliang%2C%20Feng%20Jianhua%2C%20Zhang%20Jintao%20and%20ZHANG%20Chao%20-%202022%20-%20A%20Survey%20of%20Key%20HTAP%20Database%20Technologies.pdf) |
| 2024 | **A Survey of Cloud-Native Databases** | `A Survey of Cloud-Native Databases` | [Cloud-native database](./A%20Survey%20of%20Cloud-Native%20Databases.pdf) |
| 2024 | **Iceberg** | `Apache Iceberg: The Definitive Guide` | [Table format standard](./apache-iceberg-TDG_ER1.pdf) |

## 2. Classification by Technical Domain

### 2.1 Distributed Storage Systems

- **GFS (2003)**: `The Google File System`  
  Google's distributed file system laid the foundation for large-scale data storage. Its master-worker architecture uses chunking and replication to provide reliability and scalability, making it a pioneering distributed storage system.

- **Bigtable (2006)**: `Bigtable: A Distributed Storage System for Structured Data`  
  Google's distributed storage system for structured data uses a sparse, distributed, persistent, multidimensional sorted map. It contributed important ideas to NoSQL databases and influenced systems such as HBase and Cassandra.

- **Megastore (2011)**: `Megastore: Providing scalable, highly available storage for interactive services`  
  Google's cross-data-center storage system adds ACID transaction support to Bigtable. Entity groups balance consistency and scalability and provide an approach to distributed transaction processing.

- **PolarFS (2018)**: `PolarFS: an ultra-low latency and failure resilient distributed file system for shared storage cloud database`  
  Alibaba Cloud's ultra-low-latency distributed file system is designed for cloud databases. User-space networking and RDMA enable microsecond-scale latency and illustrate the evolution of cloud-native storage.

### 2.2 Distributed Computing Frameworks

- **MapReduce (2004)**: `MapReduce: Simplified Data Processing on Large Clusters`  
  Google's distributed programming model abstracts complex parallel computation into Map and Reduce stages. It significantly simplifies large-scale data processing and inspired the Hadoop ecosystem.

- **Spark (2010)**: `Spark: Cluster computing with working sets`  
  Developed at UC Berkeley, this in-memory computing framework supports efficient iterative computation through resilient distributed datasets (RDDs). It provides richer APIs and improved performance for many workloads compared with MapReduce.
  - [Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing](./Zaharia%20et%20al.%20-%20Resilient%20Distributed%20Datasets%20A%20Fault-Tolerant%20Abstraction%20for%20In-Memory%20Cluster%20Computing.pdf), NSDI 2012
    - Significance: A foundational Spark paper.
    - Core ideas:
      - Formally introduces the RDD abstraction, including immutability, partitioning and lineage-based fault tolerance.
      - Provides a unified programming interface (transformations and actions) for general-purpose large-scale distributed computing.
    - Contributions:
      - Converts the working-set vision into a generalizable abstraction and system design.
      - Addresses reliability and scalability, laying the foundation for the subsequent Spark ecosystem.

- **S4 (2010)**: `S4: Distributed stream computing platform`  
  Yahoo!'s distributed stream computing platform uses an actor-based approach to process unbounded streams. It provides scalable real-time processing and influenced subsequent stream processing systems.

- **Storm (2014)**: `Storm@Twitter`  
  Twitter's open-source real-time stream processing system provides low-latency, reliable processing. Topologies describe computational logic; at-least-once processing and, through appropriate abstractions such as Trident, exactly-once processing semantics are supported.

- **Dataflow (2015)**: `The dataflow model: A practical approach to balancing correctness, latency, and cost in massive-scale, unbounded, out-of-order data processing`  
  Google's unified batch and stream processing model uses windows, triggers and accumulation modes to handle unbounded, out-of-order data. It provides the theoretical foundation for systems such as Apache Beam and advances unified batch and stream processing.

### 2.3 Database Systems

- **Spanner (2012)**: `Spanner: Google's globally distributed database`  
  Google's globally distributed database provides strongly consistent distributed transactions across geographic regions. TrueTime and two-phase commit address clock uncertainty and consistency challenges in distributed systems.

- **HTAP Database Technologies Survey (2023)**: `A Survey of Key HTAP Database Technologies`  
  This survey systematically reviews key technologies for hybrid transactional and analytical processing (HTAP), including storage engines, query optimization and transaction processing. It provides a reference for understanding modern database system trends.

- **Cloud-Native Database Survey (2024)**: `A Survey of Cloud-Native Databases`  
  This survey examines cloud-native database architectures, key technologies and development trends, including separation of storage and compute, elastic scaling and multitenancy.

### 2.4 Data Warehousing and Analytics

- **Hive (2008)**: `Hive: A warehousing solution over a map-reduce framework`  
  Facebook's data warehouse software provides an SQL-like query interface on Hadoop. HiveQL lowers the barrier to big data analytics, enabling traditional data analysts to process large datasets using MapReduce.

- **Dremel (2010)**: `Dremel: Interactive analysis of web-scale datasets`  
  Google's interactive analytics system uses columnar storage and a tree-shaped execution architecture to achieve query response times on the order of seconds. Its nested data model and query execution techniques influenced Apache Drill and Presto.

- **Delta Lake (2020)**: `Delta lake: high-performance ACID table storage over cloud object stores`  
  Databricks' open-source storage layer provides ACID transactions, versioning and schema evolution on object storage. Its transaction log improves data lake reliability and advances the lakehouse architecture.

- **Lakehouse (2021)**: `Lakehouse: A New Generation of Open Platforms for AI and Data Analytics`  
  This paper proposes an architecture that combines data lake flexibility with data warehouse performance. Open formats and standardized interfaces provide a unified platform for AI and analytics.

- **Iceberg (2024)**: `Apache Iceberg: The Definitive Guide`  
  This guide describes the design principles and implementation details of a modern table format. Iceberg provides snapshot isolation and schema evolution for large-scale analytical workloads.

### 2.5 Messaging Middleware

- **Kafka (2011)**: `Kafka: A distributed messaging system for log processing`  
  LinkedIn's distributed messaging system uses a publish-subscribe model for large-scale log data. Partitioning and replication provide high throughput and fault tolerance, making Kafka a core component of modern data pipelines.

### 2.6 System Infrastructure

- **Chubby (2006)**: `The Chubby lock service for loosely-coupled distributed systems`  
  Google's distributed lock service provides coarse-grained locking and reliable small-file storage for loosely coupled systems. Paxos ensures consistency and supports coordination for systems such as GFS and Bigtable.

- **Thrift (2007)**: `Thrift: Scalable cross-language services implementation`  
  Facebook's cross-language service framework supports efficient communication between different programming languages. An interface definition language (IDL) and code generation simplify distributed service development and deployment.

- **Raft (2014)**: `In search of an understandable consensus algorithm`  
  Raft is a distributed consensus algorithm designed to be easier to understand than Paxos. Leader election and log replication maintain cluster consistency. Its straightforward design and clear state transitions have led to widespread adoption.

## 3. Reading Recommendations

### 3.1 Essential Foundations

Read the foundational papers in the following order:

1. **GFS (2003)** — Understand the fundamental concepts of distributed file systems.
2. **MapReduce (2004)** — Master the core ideas of distributed computing.
3. **Bigtable (2006)** — Learn the design principles of distributed databases.

### 3.2 Advanced Reading

After mastering the foundations, explore:

1. **Spark (2010)** — Optimization strategies for in-memory computing frameworks.
2. **Spanner (2012)** — Consistency guarantees in globally distributed databases.
3. **Raft (2014)** — Implementation of distributed consensus algorithms.

### 3.3 Emerging Technologies

Explore the following developments covered by this collection:

1. **Lakehouse (2021)** — Design principles of lakehouse architecture.
2. **Cloud-Native Database Survey (2024)** — Database trends in the cloud-native era.
3. **Iceberg (2024)** — Table format standards for modern data lakes.

## 4. Related Resources

[**An Interpretation of Classic Big Data Papers**](https://time.geekbang.org/column/intro/100091101)

![Classic research papers course overview](./classic_paper.jpg)

The course is organized into five main modules:

- **Foundations:** Begin with Google's three classic papers on GFS, MapReduce and Bigtable to understand the major challenges of big data systems and the architectural approaches used to address them. Then examine Chubby for distributed locking and Thrift for serialization and RPC, connecting architectural design with fundamental computer science principles.
- **Databases:** Study the Hive, Dremel and Spark papers to understand how engineers improved upon MapReduce to meet high-performance analytical requirements at scale. Explore Megastore and Spanner to see how schemas and cross-row transactions were progressively added to Bigtable's architecture, ultimately enabling a distributed database spanning multiple data centers.
- **Real-Time Processing:** Study Storm, Kafka and Dataflow to understand how modern real-time processing systems evolved toward a unified approach to batch and streaming workloads.
- **Resource Scheduling:** Examine the Raft, Borg and Kubernetes papers to understand how resources can be efficiently utilized and systems scheduled within a data center.
- **Practical Applications:** Study the evolution of Facebook's data warehouse and Twitter's use of big data for machine learning. Learn to connect big data concepts through problem analysis and architectural understanding, enabling effective solutions to new challenges.
