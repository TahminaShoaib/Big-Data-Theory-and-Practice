# Big-Data-Theory-and-Practice

Learning materials repository for the Big Data Theory and Practice course

## 1. Introduction

This repository collects learning materials for the Big Data Theory and Practice course, including lecture notes, seminal research papers, reference books, environment configuration guides, and practical exercises. It aims to provide learners with systematic theoretical knowledge of big data and opportunities to develop practical skills.

---

## 2. [Recommended Books](./books/README.md)

- **Designing Data-Intensive Applications**
- **Hadoop: The Definitive Guide**, 4th Edition
- **Design and Implementation of Apache Spark, a Big Data Processing Framework**

---

## 3. Course Content

The course chapters are listed below:

- **Lecture 1**:

  - [Original Course Material: Lecture 01 – Overview of Big Data Technologies](./courses/chapter01/Lecture%2001%20-%20Overview%20of%20Big%20Data%20Technologies.pdf)
  - [**1. History of Big Data – From Core Concepts to Ecosystem Evolution**](./courses/chapter01/Supplement%20-%20History%20of%20Big%20Data%20-%20From%20Core%20Concepts%20to%20Ecosystem%20Evolution.pdf)
  - [Reference Materials](./courses/chapter01/reference-materials/)
    - [History of Big Data](./courses/chapter01/reference-materials/History%20of%20Big%20Data.md)
    - [Comparative Study: Linux File Systems](./courses/chapter01/reference-materials/Linux_Filesystem_intro.md)

- **Lecture 2**:

  - [Original Course Material: Lecture 02 – Distributed Coordination Service ZooKeeper](./courses/chapter02/Lecture%2002%20-%20Distributed%20Coordination%20Service%20ZooKeeper.pdf)
  - [**1. Overview of Distributed Systems**](./courses/chapter02/reference-materials/Overview%20of%20Distributed%20Systems.md) ([PPT](./courses/chapter02/1.%20Overview%20of%20Distributed%20Systems.pptx))
  - [**2. Chubby Distributed Lock Service**](./courses/chapter02/reference-materials/Chubby%20Distributed%20Lock%20Service.md) ([PPT](./courses/chapter02/2.%20Chubby%20Distributed%20Lock%20Service.pptx))
  - [**3. Paxos Explained: Theoretical Foundations of Distributed Consensus**](./courses/chapter02/reference-materials/paxos/Introduction%20to%20Paxos.md) ([PDF](./courses/chapter02/3.%20Basic%20Paxos%20-%20Two-Phase%20Consensus%20Explained.pdf))
  - [**4. ZooKeeper Leader Election Explained**](./courses/chapter02/reference-materials/ZooKeeper%20Leader%20Election%20Explained.md) ([PPT](./courses/chapter02/4.%20ZooKeeper%20Leader%20Election%20Explained.pptx))
  - [Reference Materials](./courses/chapter02/reference-materials/)

- **Lecture 3**:

  - [Original Course Material: Lecture 03 – Distributed File System HDFS (Part I)](./courses/chapter03/Lecture%2003%20-%20Distributed%20File%20System%20HDFS%20Part%20I.pdf)
  - [**1. Google File System (GFS) – Design and Implementation of Large-Scale Distributed Storage Systems**](./courses/chapter03/reference-materials/GFS.md) ([PPT](./courses/chapter03/Google%20File%20System%20%28GFS%29%20-%20Design%20and%20Implementation%20of%20Large-Scale%20Distributed%20Storage.pptx))
  - [**2. HDFS Principles and Architecture**](./courses/chapter03/reference-materials/HDFS.md) ([PPT](./courses/chapter03/HDFS%20Principles%20and%20Architecture.pptx))
  - [Reference Materials](./courses/chapter03/reference-materials/)
    - [HDFS Read and Write Operations Explained](./courses/chapter03/reference-materials/HDFS%20Read%20and%20Write%20Operations%20Explained.md)

- **Lecture 4**:

  - [Original Course Material: Lecture 03 – Distributed File System HDFS (Part II)](./courses/chapter04/Lecture%2003%20-%20Distributed%20File%20System%20HDFS%20Part%20II.pdf)
  - [**1. HDFS Key Concepts Review**](./courses/chapter04/HDFS%20Key%20Concepts%20Review.md) ([PPT](./courses/chapter04/HDFS%20Review.pptx))
  - [**2. Common HDFS Operations**](./courses/chapter04/Common%20HDFS%20Operations.md)

- **Exercise 1**:

  - [Exercise 1: HDFS Operations](./courses/chapter04/exercise_1.md)

- **Lecture 5**:

  - [Original Course Material: Lecture 04 – Distributed Computing Framework MapReduce](./courses/chapter05/Lecture%2004%20-%20Distributed%20Computing%20Framework%20MapReduce.pdf)
  - [**1. Core Principles of MapReduce**](./courses/chapter05/map-reduce.md) ([PPT](./courses/chapter05/MapReduce%20Distributed%20Computing%20Framework.pptx))
  - [Student Guide](./courses/chapter05/student-guide.md)

- **Lecture 6**:

  - [Original Course Material: Lecture 05 – Distributed Resource Management System YARN](./courses/chapter06/Lecture%2005%20-%20Distributed%20Resource%20Management%20System%20YARN.pdf)
  - [**1. YARN Distributed Resource Management and Scheduling**](./courses/chapter06/yarn.md) ([PPT](./courses/chapter06/1.%20YARN%20Distributed%20Resource%20Management%20and%20Scheduling.pptx))
  - [YARN and Kubernetes – In-Depth Analysis of Underlying Resource Isolation Technologies](./courses/chapter06/YARN%20and%20Kubernetes%20-%20In-Depth%20Analysis%20of%20Resource%20Isolation.md) ([PPT](./courses/chapter06/2.%20From%20Linux%20Kernel%20to%20Application%20Layer%20-%20YARN%20and%20Kubernetes%20Resource%20Isolation.pptx))

- **Exercise 2**:

  - [Exercise 2: Practical YARN Resource Management](./courses/chapter06/excerise_2/)

- **Lecture 7**:

  - [Original Course Material: Lecture 06 – Distributed Computing Framework Spark](./courses/chapter07/Lecture%2006%20-%20Distributed%20Computing%20Framework%20Spark.pdf)
  - [**1. Apache Spark Design and Implementation**](./courses/chapter07/Apache%20Spark%20Design%20and%20Implementation.md) ([PPT](./courses/chapter07/1.%20Apache%20Spark%20Design%20and%20Implementation.pptx))
  - [Spark on Kubernetes – Architecture and Components](./courses/chapter07/Spark%20on%20Kubernetes.md) ([PPT](./courses/chapter07/2.%20Spark%20on%20Kubernetes%20-%20Architecture%20and%20Components.pptx))
  - [Spark 3.5 Demonstration Project](./courses/chapter07/spark-3.5-demo/)

- **Lecture 8**:

  - [Original Course Material: Lecture 07 – Data Warehouse Development Tool Hive](./courses/chapter08/Lecture%2007%20-%20Data%20Warehouse%20Development%20Tool%20Hive.pdf)
  - [**1. Apache Hive Design and Implementation**](./courses/chapter08/Apache%20Hive%20Design%20and%20Implementation.md) ([PPT](./courses/chapter08/1.%20Apache%20Hive%20Design%20and%20Implementation.pptx))
  - [**2. Columnar Storage: Parquet File Format Explained**](./courses/chapter08/Columnar%20Storage%20-%20Parquet%20File%20Format%20Explained.md) ([PPT](./courses/chapter08/2.%20In-Depth%20Analysis%20of%20the%20Parquet%20File%20Format.pptx))
  - [Parquet Practical Exercises](./courses/chapter08/parquet-practice-project/Parquet%20Practical%20Exercises.md)
    - [Parquet Practical Project](./courses/chapter08/parquet-practice-project/)

- **Lecture 9**:

  - [Original Course Material: Lecture 08 – Distributed NoSQL Database HBase](./courses/chapter09/Lecture%2008%20-%20Distributed%20NoSQL%20Database%20HBase.pdf)
  - [**1. Bigtable Paper Explained**](./courses/chapter09/Bigtable%20Paper%20Explained.md) ([PPT](./courses/chapter09/1.%20Bigtable%20Paper%20Explained.pptx))
  - [**2. HBase Design and Implementation**](./courses/chapter09/HBase%20Design%20and%20Implementation.md) ([PPT](./courses/chapter09/3.%20HBase%20Design%20and%20Implementation.pptx))
  - [**3. Introduction to LSM-Tree**](./courses/chapter09/java-lsm-tree/docs/lsm-tree-intro.md) ([PPT](./courses/chapter09/2.%20Introduction%20to%20LSM-Tree.pptx))
    - [LSM-Tree Practical Project](./courses/chapter09/java-lsm-tree/)
  - [Further Reading: Survey of Feed Stream System Architecture Evolution](./courses/chapter09/feed_stream_architecture_review.md)
  - [Supplementary Materials](./courses/chapter09/supplementary-materials/)
    - [From Four Billion Integers to HBase: Abstraction and Evolution of a Membership Test Problem](./courses/chapter09/supplementary-materials/membership_test.md)
    - [Presentation by the Bigtable Authors (2005)](./courses/chapter09/supplementary-materials/bigtable-uw-2005.pdf)
    - [Introduction to Bloom Filters](./courses/chapter09/supplementary-materials/bloom_filter_intro.md)
    - [LSM vs B-Tree](./courses/chapter09/supplementary-materials/lsm_vs_btree.md)

- **Lecture 10**:

  - [Original Course Material: Lecture 09 – Distributed Message Queue Kafka](./courses/chapter10/Lecture%2009%20-%20Distributed%20Message%20Queue%20Kafka.pdf)
  - [**1. Kafka Design and Implementation**](./courses/chapter10/Kafka%20Design%20and%20Implementation.md) ([PPT](./courses/chapter10/1.%20Kafka%20Design%20and%20Implementation.pptx))
  - [**2. Kafka Log Collection Architecture Case Study**](./courses/chapter10/Kafka%20Log%20Collection%20Architecture%20Case%20Study.md)
  - [Kafka Practical Examples](./courses/chapter10/examples/README.md)

- **Lecture 11**:

  - [Original Course Material: Lecture 10 – Distributed Data Collection Tool Flume](./courses/chapter11/Lecture%2010%20-%20Distributed%20Data%20Collection%20Tool%20Flume.pdf)
  - [Original Course Material: Lecture 11 – Distributed Stream Processing Framework Flink](./courses/chapter11/Lecture%2011%20-%20Distributed%20Stream%20Processing%20Framework%20Flink.pdf)
  - [**1. Introduction to Streaming Computing from ETL**](./courses/chapter11/Introduction%20to%20Streaming%20Computing%20from%20ETL.md) ([PPT](./courses/chapter11/1.%20Introduction%20to%20Streaming%20Computing%20from%20ETL.pptx))
  - [**2. Flink Design and Implementation**](./courses/chapter11/Flink%20Design%20and%20Implementation.md) ([PPT](./courses/chapter11/2.%20Flink%20Design%20and%20Implementation.pptx))
  - [Hands-on Stream Processing Series](./courses/chapter11/hands-on-streaming/README.md)
  - [Supplementary Materials](./courses/chapter11/supplementary-materials/)
    - [Lambda and Kappa Architectures](./courses/chapter11/supplementary-materials/Lambda_and_Kappa_Architecture.md)
    - [State and Fault Tolerance: Intuitive Explanations](./courses/chapter11/supplementary-materials/State%20and%20Fault%20Tolerance%20Explained.md)
    - [Watermarks: Intuitive Explanations and Examples](./courses/chapter11/supplementary-materials/Watermarks%20Explained%20with%20Examples.md)
    - [Window Mechanisms and Watermark Coordination Explained](./courses/chapter11/supplementary-materials/Window%20Mechanisms%20and%20Watermark%20Coordination%20Explained.md)

- **Lecture 12**:

  - [Original Course Material: Lecture 12 – Overview of Data Warehouses and Data Marts](./courses/chapter12/Lecture%2012%20-%20Overview%20of%20Data%20Warehouses%20and%20Data%20Marts.pdf)
  - [Original Course Material: Lecture 13 – Overview of Data Lakes](./courses/chapter12/Lecture%2013%20-%20Overview%20of%20Data%20Lakes.pdf)
  - [**1. Layered Data Warehouse Architecture Explained**](./courses/chapter12/supplementary-materials/Layered%20Data%20Warehouse%20Architecture%20Explained.md) ([PPT](./courses/chapter12/1.%20Layered%20Data%20Warehouse%20Architecture.pptx))
  - [**2. Table Format Technologies Explained**](./courses/chapter12/supplementary-materials/Table%20Format%20Technologies%20Explained.md) ([PPT](./courses/chapter12/2.%20Table%20Format%20Technologies%20Explained.pptx))
  - [**3. In-Depth Analysis of Iceberg Core Mechanisms**](./courses/chapter12/supplementary-materials/In-Depth%20Analysis%20of%20Iceberg%20Core%20Mechanisms.md) ([PPT](./courses/chapter12/3.%20In-Depth%20Analysis%20of%20Iceberg%20Core%20Mechanisms.pptx))
  - [**4. From Data Warehouses to Lakehouses: Evolution and Principles of Modern Data Architecture**](./courses/chapter12/From%20Data%20Warehouses%20to%20Data%20Lakes.md) ([PPT](./courses/chapter12/4.%20From%20Data%20Warehouses%20to%20Lakehouse%20Architecture.pptx))
  - [Supplementary Materials](./courses/chapter12/supplementary-materials/)
    - [From Data Warehouses to Lakehouses – Instructional Design and Assignments](./courses/chapter12/supplementary-materials/From%20Data%20Warehouses%20to%20Lakehouses%20-%20Instructional%20Design%20and%20Assignments.md)

- **Other Topics**:

  - [Introduction to the Gossip Protocol](./courses/other/gossip-protocol-intro.md)
  - [Gossip Protocol Experiment](./courses/other/gossip-lab/README.md)

- **Revision**:

  - [Revision Slides](./courses/revision/Big%20Data%20Theory%20and%20Practice%20I%20-%20Chapter%20Revision%20Outline.pptx)
  - [Chapter Revision Outline](./courses/revision/Big%20Data%20Theory%20and%20Practice%20I%20-%20Chapter%20Revision%20Outline.md)
  - [Reference Answers to Review Questions](./courses/revision/Big%20Data%20Theory%20and%20Practice%20I%20-%20Review%20Questions%20and%20Reference%20Answers.md)

---

## 4. Reference Papers

A collection of seminal research papers in the field of big data.

| **Year** | **Technology/System**        | **Paper Title**                                                                                                                                     | **Technical Area**                                                                                                                                                                         |
| -------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2003     | **GFS**              | `The Google File System`                                                                                                                         | [Distributed File Systems](./paper/gfs-sosp2003.pdf)                                                                                                                                           |
| 2004     | **MapReduce**        | `MapReduce: Simplified Data Processing on Large Clusters`                                                                                        | [Distributed Computing Framework](./paper/Dean%20and%20Ghemawat%20-%202008%20-%20MapReduce%20simplified%20data%20processing%20on%20large%20clu.pdf)                                                    |
| 2006     | **Bigtable**         | `Bigtable: A Distributed Storage System for Structured Data`                                                                                     | [Distributed Databases](./paper/Chang%20et%20al.%20-%202008%20-%20Bigtable%20A%20Distributed%20Storage%20System%20for%20Structu.pdf)                                                                |
| 2006     | **Chubby**           | `The Chubby lock service for loosely-coupled distributed systems`                                                                                | [Distributed Lock Service](./paper/Burrows%20-%202006%20-%20The%20Chubby%20lock%20service%20for%20loosely-coupled%20distributed%20systems.pdf)                                                   |
| 2007     | **Thrift**           | `Thrift: Scalable cross-language services implementation`                                                                                        | [RPC Framework](./paper/Slee%20et%20al.%20-%20Thrift%20Scalable%20Cross-Language%20Services%20Implementation.pdf)                                                                               |
| 2008     | **Hive**             | `Hive: A warehousing solution over a map-reduce framework`                                                                                       | [Data Warehousing](./paper/Thusoo%20et%20al.%20-%202009%20-%20Hive%20a%20warehousing%20solution%20over%20a%20map-reduce%20framework.pdf)                                                           |
| 2010     | **Dremel**           | `Dremel: Interactive analysis of web-scale datasets`                                                                                             | [Interactive Query Engine](./paper/Melnik%20et%20al.%20-%20Dremel%20Interactive%20Analysis%20of%20Web-Scale%20Datasets.pdf)                                                                          |
| 2010     | **Spark**            | `Spark: Cluster computing with working sets`                                                                                                     | [In-Memory Computing Framework](./paper/Zaharia%20et%20al.%20-%20Spark%20Cluster%20Computing%20with%20Working%20Sets.pdf)                                                                                   |
| 2010     | **S4**               | `S4: Distributed stream computing platform`                                                                                                      | [Stream Computing Platform](./paper/Neumeyer%20et%20al.%20-%202010%20-%20S4%20Distributed%20Stream%20Computing%20Platform.pdf)                                                                            |
| 2011     | **Megastore**        | `Megastore: Providing scalable, highly available storage for interactive services`                                                               | [Distributed Storage](./paper/Baker%20et%20al.%20-%20Megastore%20Providing%20Scalable%2C%20Highly%20Available%20Storage%20for%20Interactive%20Services.pdf)                                           |
| 2011     | **Kafka**            | `Kafka: A distributed messaging system for log processing`                                                                                       | [Messaging System](./paper/Kreps%20et%20al.%20-%20Kafka%20a%20Distributed%20Messaging%20System%20for%20Log%20Processing.pdf)                                                                   |
| 2012     | **Spanner**          | `Spanner: Google's globally distributed database`                                                                                                | [Globally Distributed Database](./paper/Corbett%20et%20al.%20-%20Spanner%20Google%E2%80%99s%20Globally-Distributed%20Database.pdf)                                                                              |
| 2014     | **Storm**            | `Storm@Twitter`                                                                                                                                  | [Real-Time Stream Processing](./paper/Toshniwal%20et%20al.%20-%202014%20-%20Storm%40twitter.pdf)                                                                                                              |
| 2014     | **Raft**             | `In search of an understandable consensus algorithm`                                                                                             | [Distributed Consensus Algorithm](./paper/Ongaro%20and%20Ousterhout%20-%20In%20Search%20of%20an%20Understandable%20Consensus%20Algorithm.pdf)                                                              |
| 2015     | **Dataflow**         | `The dataflow model: A practical approach to balancing correctness, latency, and cost in massive-scale, unbounded, out-of-order data processing` | [Stream Processing Model](./paper/Akidau%20et%20al.%20-%202015%20-%20The%20dataflow%20model%20a%20practical%20approach%20to%20balancing%20correctness%2C%20latency%2C%20and%20cost%20in%20massive-scal.pdf) |
| 2018     | **PolarFS**          | `PolarFS: an ultra-low latency and failure resilient distributed file system for shared storage cloud database`                                  | [Cloud-Native File System](./paper/Cao%20et%20al.%20-%202018%20-%20PolarFS%20an%20ultra-low%20latency%20and%20failure%20resilien.pdf)                                                                |
| 2020     | **Delta Lake**       | `Delta lake: high-performance ACID table storage over cloud object stores`                                                                       | [Data Lake Storage](./paper/Armbrust%20et%20al.%20-%202020%20-%20Delta%20lake%20high-performance%20ACID%20table%20storage%20ov.pdf)                                                               |
| 2021     | **Lakehouse**        | `Lakehouse: A New Generation of Open Platforms for AI and Data Analytics`                                                                        | [Lakehouse Architecture](./paper/Armbrust%20et%20al.%20-%202021%20-%20Lakehouse%20A%20New%20Generation%20of%20Open%20Platforms%20that.pdf)                                                           |
| 2023     | **HTAP Survey**        | `A Survey of Key HTAP Database Technologies`                                                                                                                        | [Hybrid Transactional/Analytical Processing](./paper/Zhang%20Chao%2C%20Li%20Guoliang%2C%20Feng%20Jianhua%2C%20Zhang%20Jintao%20and%20ZHANG%20Chao%20-%202022%20-%20A%20Survey%20of%20Key%20HTAP%20Database%20Technologies.pdf)                                                             |
| 2024     | **A Survey of Cloud-Native Databases** | `A Survey of Cloud-Native Databases`                                                                                                                               | [Cloud-Native Databases](./paper/A%20Survey%20of%20Cloud-Native%20Databases.pdf)                                                                                                                                         |
| 2024     | **Iceberg**          | `Apache Iceberg: The Definitive Guide`                                                                                                           | [Table Format Standard](./paper/apache-iceberg-TDG_ER1.pdf)                                                                                                                                     |

## 5. Environment Setup

Hadoop environment configuration guides and deployment scripts

### 5.1 Single-Node Cluster Deployment (Development and Testing Environment)

- [Single-Node Cluster Configuration Guide](./env-setup/signle-node/single-node-cluster.md) - Complete tutorial for deploying a single-node Hadoop cluster
- [School of Software Configuration](./env-setup/signle-node/single-node-cluster_se_school.md) - Configuration guide tailored to the School of Software environment
- [Windows Environment Configuration](./env-setup/signle-node/single-node-cluster_windows.md) - Hadoop configuration on Windows

### 5.2 Multi-Node Cluster Deployment (Job Execution Environment)

- [Multi-Node Cluster Configuration Guide](./env-setup/multi-node/multi-node-cluster.md) - Multi-node cluster deployment
- [Multi-User Environment Configuration](./env-setup/multi-node/multi-user-setup.md) - Shared cluster configuration for multiple users
- [Cluster Deployment Scripts](./env-setup/multi-node/cluster-setup-scripts/) - Collection of automated deployment scripts

---
