# Big-Data-Theory-and-Practice

《大数据理论与实践》课程学习材料仓库

## 1. 简介

本仓库是《大数据理论与实践》课程的学习材料集合，包含课程讲义、经典论文、参考书籍、环境配置指南和实践练习等内容。旨在为学习者提供系统性的大数据理论知识和实践技能培养。

---

## 2. [参考书籍](./books/README.md)

- 《**数据密集型应用设计**》（Designing Data-Intensive Applications）
- 《**Hadoop 权威指南**》第 4 版
- 《**大数据处理框架 Apache Spark 设计与实现**》

---

## 3 课程

以下是课程章节内容：

- **第一讲**:

  - [原教材：第 01 讲-大数据技术综述](./courses/chapter01/Lecture%2001%20-%20Overview%20of%20Big%20Data%20Technologies.pdf)
  - [**1. 大数据发展的历史-从核心理念到生态演化**](./courses/chapter01/Supplement%20-%20History%20of%20Big%20Data%20-%20From%20Core%20Concepts%20to%20Ecosystem%20Evolution.pdf)
  - [参考资料](./courses/chapter01/reference-materials/)
    - [大数据发展历史](./courses/chapter01/reference-materials/History%20of%20Big%20Data.md)
    - [对比学习：Linux 文件系统](./courses/chapter01/reference-materials/Linux_Filesystem_intro.md)

- **第二讲**：

  - [原教材：第 02 讲-分布式协调服务 ZooKeeper](./courses/chapter02/Lecture%2002%20-%20Distributed%20Coordination%20Service%20ZooKeeper.pdf)
  - [**1. 分布式系统概述**](./courses/chapter02/reference-materials/Overview%20of%20Distributed%20Systems.md) ([PPT](./courses/chapter02/1.%20Overview%20of%20Distributed%20Systems.pptx))
  - [**2. Chubby 分布式锁服务**](./courses/chapter02/reference-materials/Chubby%20Distributed%20Lock%20Service.md) ([PPT](./courses/chapter02/2.%20Chubby%20Distributed%20Lock%20Service.pptx))
  - [**3. Paxos 算法详解：分布式共识的理论基础**](./courses/chapter02/reference-materials/paxos/Introduction%20to%20Paxos.md) ([PDF](./courses/chapter02/3.%20Basic%20Paxos%20-%20Two-Phase%20Consensus%20Explained.pdf))
  - [**4. ZooKeeper Leader 选举机制详解**](./courses/chapter02/reference-materials/ZooKeeper%20Leader%20Election%20Explained.md) ([PPT](./courses/chapter02/4.%20ZooKeeper%20Leader%20Election%20Explained.pptx))
  - [参考资料](./courses/chapter02/reference-materials/)

- **第三讲**：

  - [原教材：第 03 讲-分布式文件系统 HDFS（上）](./courses/chapter03/Lecture%2003%20-%20Distributed%20File%20System%20HDFS%20Part%20I.pdf)
  - [**1. Google File System (GFS) - 大规模分布式存储系统的设计与实现**](./courses/chapter03/reference-materials/GFS.md) ([PPT](./courses/chapter03/Google%20File%20System%20%28GFS%29%20-%20Design%20and%20Implementation%20of%20Large-Scale%20Distributed%20Storage.pptx))
  - [**2. HDFS 分布式文件系统原理与架构**](./courses/chapter03/reference-materials/HDFS.md) ([PPT](./courses/chapter03/HDFS%20Principles%20and%20Architecture.pptx))
  - [参考资料](./courses/chapter03/reference-materials/)
    - [HDFS 读写流程详解](./courses/chapter03/reference-materials/HDFS%20Read%20and%20Write%20Operations%20Explained.md)

- **第四讲**：

  - [原教材：第 03 讲-分布式文件系统 HDFS（下）](./courses/chapter04/Lecture%2003%20-%20Distributed%20File%20System%20HDFS%20Part%20II.pdf)
  - [**1. HDFS 关键概念复习文档**](./courses/chapter04/HDFS%20Key%20Concepts%20Review.md) ([PPT](./courses/chapter04/HDFS%20Review.pptx))
  - [**2. HDFS 常见操作**](./courses/chapter04/Common%20HDFS%20Operations.md)

- **练习一**：

  - [练习 1：HDFS 操作](./courses/chapter04/exercise_1.md)

- **第五讲**：

  - [原教材：第 04 讲-分布式计算框架 MapReduce](./courses/chapter05/Lecture%2004%20-%20Distributed%20Computing%20Framework%20MapReduce.pdf)
  - [**1. MapReduce 核心原理**](./courses/chapter05/map-reduce.md) ([PPT](./courses/chapter05/MapReduce%20Distributed%20Computing%20Framework.pptx))
  - [学生使用指南](./courses/chapter05/student-guide.md)

- **第六讲**：

  - [原教材：第 05 讲-分布式资源管理系统 YARN](./courses/chapter06/Lecture%2005%20-%20Distributed%20Resource%20Management%20System%20YARN.pdf)
  - [**1. YARN 分布式资源管理与调度**](./courses/chapter06/yarn.md) ([PPT](./courses/chapter06/1.%20YARN%20Distributed%20Resource%20Management%20and%20Scheduling.pptx))
  - [YARN 与 Kubernetes 底层隔离技术深度分析](./courses/chapter06/YARN%20and%20Kubernetes%20-%20In-Depth%20Analysis%20of%20Resource%20Isolation.md) ([PPT](./courses/chapter06/2.%20From%20Linux%20Kernel%20to%20Application%20Layer%20-%20YARN%20and%20Kubernetes%20Resource%20Isolation.pptx))

- **练习二**：

  - [练习二：YARN 资源管理实践](./courses/chapter06/excerise_2/)

- **第七讲**：

  - [原教材：第 06 讲-分布式计算框架 Spark](./courses/chapter07/Lecture%2006%20-%20Distributed%20Computing%20Framework%20Spark.pdf)
  - [**1. Apache Spark 设计与实现**](./courses/chapter07/Apache%20Spark%20Design%20and%20Implementation.md) ([PPT](./courses/chapter07/1.%20Apache%20Spark%20Design%20and%20Implementation.pptx))
  - [Spark on Kubernetes 架构及组件介绍](./courses/chapter07/Spark%20on%20Kubernetes.md) ([PPT](./courses/chapter07/2.%20Spark%20on%20Kubernetes%20-%20Architecture%20and%20Components.pptx))
  - [Spark 3.5 演示项目](./courses/chapter07/spark-3.5-demo/)

- **第八讲**:

  - [原教材：第 07 讲-数据仓库开发工具 Hive](./courses/chapter08/Lecture%2007%20-%20Data%20Warehouse%20Development%20Tool%20Hive.pdf)
  - [**1. Apache Hive 设计与实现**](./courses/chapter08/Apache%20Hive%20Design%20and%20Implementation.md) ([PPT](./courses/chapter08/1.%20Apache%20Hive%20Design%20and%20Implementation.pptx))
  - [**2. 列式存储：Parquet 文件格式解析**](./courses/chapter08/Columnar%20Storage%20-%20Parquet%20File%20Format%20Explained.md) ([PPT](./courses/chapter08/2.%20In-Depth%20Analysis%20of%20the%20Parquet%20File%20Format.pptx))
  - [Parquet 实践练习](./courses/chapter08/parquet-practice-project/Parquet%20Practical%20Exercises.md)
    - [Parquet 实践项目](./courses/chapter08/parquet-practice-project/)

- **第九讲**:

  - [原教材：第 08 讲-分布式 NoSQL 数据库 HBase](./courses/chapter09/Lecture%2008%20-%20Distributed%20NoSQL%20Database%20HBase.pdf)
  - [**1. Bigtable 论文详解**](./courses/chapter09/Bigtable%20Paper%20Explained.md) ([PPT](./courses/chapter09/1.%20Bigtable%20Paper%20Explained.pptx))
  - [**2. HBase 设计与实现**](./courses/chapter09/HBase%20Design%20and%20Implementation.md) ([PPT](./courses/chapter09/3.%20HBase%20Design%20and%20Implementation.pptx))
  - [**3. LSM-Tree 入门**](./courses/chapter09/java-lsm-tree/docs/lsm-tree-intro.md) ([PPT](./courses/chapter09/2.%20Introduction%20to%20LSM-Tree.pptx))
    - [LSM-Tree 实践项目](./courses/chapter09/java-lsm-tree/))
  - [延伸：Feed 流系统架构演进综述](./courses/chapter09/feed_stream_architecture_review.md)
  - [辅助材料](./courses/chapter09/supplementary-materials/)
    - [从 40 亿整数到 HBase：一个 Membership Test 问题的抽象与演化](./courses/chapter09/supplementary-materials/membership_test.md)
    - [Bigtable 作者演讲稿 (2005)](./courses/chapter09/supplementary-materials/bigtable-uw-2005.pdf)
    - [Bloom Filter 简介](./courses/chapter09/supplementary-materials/bloom_filter_intro.md)
    - [LSM vs B-Tree](./courses/chapter09/supplementary-materials/lsm_vs_btree.md)

- **第十讲**：

  - [原教材：第 09 讲-分布式消息队列 Kafka](./courses/chapter10/Lecture%2009%20-%20Distributed%20Message%20Queue%20Kafka.pdf)
  - [**1. Kafka 设计与实现**](./courses/chapter10/Kafka%20Design%20and%20Implementation.md) ([PPT](./courses/chapter10/1.%20Kafka%20Design%20and%20Implementation.pptx))
  - [**2. Kafka 日志收集架构设计案例**](./courses/chapter10/Kafka%20Log%20Collection%20Architecture%20Case%20Study.md)
  - [Kafka 实践示例](./courses/chapter10/examples/README.md)

- **第十一讲**：

  - [原教材：第 10 讲-分布式数据采集工具 Flume](./courses/chapter11/Lecture%2010%20-%20Distributed%20Data%20Collection%20Tool%20Flume.pdf)
  - [原教材：第 11 讲-分布式流处理框架 Flink](./courses/chapter11/Lecture%2011%20-%20Distributed%20Stream%20Processing%20Framework%20Flink.pdf)
  - [**1. 从 ETL 到流式计算入门**](./courses/chapter11/Introduction%20to%20Streaming%20Computing%20from%20ETL.md) ([PPT](./courses/chapter11/1.%20Introduction%20to%20Streaming%20Computing%20from%20ETL.pptx))
  - [**2. Flink 设计与实现**](./courses/chapter11/Flink%20Design%20and%20Implementation.md) ([PPT](./courses/chapter11/2.%20Flink%20Design%20and%20Implementation.pptx))
  - [流式计算动手实践系列](./courses/chapter11/hands-on-streaming/README.md)
  - [辅助材料](./courses/chapter11/supplementary-materials/)
    - [Lambda 与 Kappa 架构](./courses/chapter11/supplementary-materials/Lambda_and_Kappa_Architecture.md)
    - [State 与容错机制直观解释](./courses/chapter11/supplementary-materials/State%20and%20Fault%20Tolerance%20Explained.md)
    - [Watermark 直观解释与示例](./courses/chapter11/supplementary-materials/Watermarks%20Explained%20with%20Examples.md)
    - [Window 机制与 Watermark 协同详解](./courses/chapter11/supplementary-materials/Window%20Mechanisms%20and%20Watermark%20Coordination%20Explained.md)

- **第十二讲**：

  - [原教材：第 12 讲-数据仓库与数据集市概述](./courses/chapter12/Lecture%2012%20-%20Overview%20of%20Data%20Warehouses%20and%20Data%20Marts.pdf)
  - [原教材：第 13 讲-数据湖概述](./courses/chapter12/Lecture%2013%20-%20Overview%20of%20Data%20Lakes.pdf)
  - [**1. 数仓分层架构详解**](./courses/chapter12/supplementary-materials/Layered%20Data%20Warehouse%20Architecture%20Explained.md) ([PPT](./courses/chapter12/1.%20Layered%20Data%20Warehouse%20Architecture.pptx))
  - [**2. Table Format 技术详解**](./courses/chapter12/supplementary-materials/Table%20Format%20Technologies%20Explained.md) ([PPT](./courses/chapter12/2.%20Table%20Format%20Technologies%20Explained.pptx))
  - [**3. Iceberg 核心机制深度剖析**](./courses/chapter12/supplementary-materials/In-Depth%20Analysis%20of%20Iceberg%20Core%20Mechanisms.md) ([PPT](./courses/chapter12/3.%20In-Depth%20Analysis%20of%20Iceberg%20Core%20Mechanisms.pptx))
  - [**4. 从数据仓库到湖仓一体：现代数据架构的演进与原理**](./courses/chapter12/From%20Data%20Warehouses%20to%20Data%20Lakes.md) ([PPT](./courses/chapter12/4.%20From%20Data%20Warehouses%20to%20Lakehouse%20Architecture.pptx))
  - [辅助材料](./courses/chapter12/supplementary-materials/)
    - [从数据仓库到湖仓一体-教学设计与作业](./courses/chapter12/supplementary-materials/From%20Data%20Warehouses%20to%20Lakehouses%20-%20Instructional%20Design%20and%20Assignments.md)

- **其他**：

  - [Gossip 协议介绍](./courses/other/gossip-protocol-intro.md)
  - [Gossip 协议实验](./courses/other/gossip-lab/README.md)

- **复习**：

  - [复习 PPT](./courses/revision/Big%20Data%20Theory%20and%20Practice%20I%20-%20Chapter%20Revision%20Outline.pptx)
  - [章节复习提纲](./courses/revision/Big%20Data%20Theory%20and%20Practice%20I%20-%20Chapter%20Revision%20Outline.md)
  - [思考题参考答案](./courses/revision/Big%20Data%20Theory%20and%20Practice%20I%20-%20Review%20Questions%20and%20Reference%20Answers.md)

---

## 4. 参考论文

大数据领域的经典论文集合。

| **年份** | **技术/系统**        | **论文标题**                                                                                                                                     | **技术领域**                                                                                                                                                                         |
| -------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2003     | **GFS**              | `The Google File System`                                                                                                                         | [分布式文件系统](./paper/gfs-sosp2003.pdf)                                                                                                                                           |
| 2004     | **MapReduce**        | `MapReduce: Simplified Data Processing on Large Clusters`                                                                                        | [分布式计算框架](./paper/Dean%20and%20Ghemawat%20-%202008%20-%20MapReduce%20simplified%20data%20processing%20on%20large%20clu.pdf)                                                    |
| 2006     | **Bigtable**         | `Bigtable: A Distributed Storage System for Structured Data`                                                                                     | [分布式数据库](./paper/Chang%20et%20al.%20-%202008%20-%20Bigtable%20A%20Distributed%20Storage%20System%20for%20Structu.pdf)                                                                |
| 2006     | **Chubby**           | `The Chubby lock service for loosely-coupled distributed systems`                                                                                | [分布式锁服务](./paper/Burrows%20-%202006%20-%20The%20Chubby%20lock%20service%20for%20loosely-coupled%20distributed%20systems.pdf)                                                   |
| 2007     | **Thrift**           | `Thrift: Scalable cross-language services implementation`                                                                                        | [RPC 框架](./paper/Slee%20et%20al.%20-%20Thrift%20Scalable%20Cross-Language%20Services%20Implementation.pdf)                                                                               |
| 2008     | **Hive**             | `Hive: A warehousing solution over a map-reduce framework`                                                                                       | [数据仓库](./paper/Thusoo%20et%20al.%20-%202009%20-%20Hive%20a%20warehousing%20solution%20over%20a%20map-reduce%20framework.pdf)                                                           |
| 2010     | **Dremel**           | `Dremel: Interactive analysis of web-scale datasets`                                                                                             | [交互式查询引擎](./paper/Melnik%20et%20al.%20-%20Dremel%20Interactive%20Analysis%20of%20Web-Scale%20Datasets.pdf)                                                                          |
| 2010     | **Spark**            | `Spark: Cluster computing with working sets`                                                                                                     | [内存计算框架](./paper/Zaharia%20et%20al.%20-%20Spark%20Cluster%20Computing%20with%20Working%20Sets.pdf)                                                                                   |
| 2010     | **S4**               | `S4: Distributed stream computing platform`                                                                                                      | [流计算平台](./paper/Neumeyer%20et%20al.%20-%202010%20-%20S4%20Distributed%20Stream%20Computing%20Platform.pdf)                                                                            |
| 2011     | **Megastore**        | `Megastore: Providing scalable, highly available storage for interactive services`                                                               | [分布式存储](./paper/Baker%20et%20al.%20-%20Megastore%20Providing%20Scalable%2C%20Highly%20Available%20Storage%20for%20Interactive%20Services.pdf)                                           |
| 2011     | **Kafka**            | `Kafka: A distributed messaging system for log processing`                                                                                       | [消息队列系统](./paper/Kreps%20et%20al.%20-%20Kafka%20a%20Distributed%20Messaging%20System%20for%20Log%20Processing.pdf)                                                                   |
| 2012     | **Spanner**          | `Spanner: Google's globally distributed database`                                                                                                | [全球分布式数据库](./paper/Corbett%20et%20al.%20-%20Spanner%20Google%E2%80%99s%20Globally-Distributed%20Database.pdf)                                                                              |
| 2014     | **Storm**            | `Storm@Twitter`                                                                                                                                  | [实时流处理](./paper/Toshniwal%20et%20al.%20-%202014%20-%20Storm%40twitter.pdf)                                                                                                              |
| 2014     | **Raft**             | `In search of an understandable consensus algorithm`                                                                                             | [分布式一致性算法](./paper/Ongaro%20and%20Ousterhout%20-%20In%20Search%20of%20an%20Understandable%20Consensus%20Algorithm.pdf)                                                              |
| 2015     | **Dataflow**         | `The dataflow model: A practical approach to balancing correctness, latency, and cost in massive-scale, unbounded, out-of-order data processing` | [流处理模型](./paper/Akidau%20et%20al.%20-%202015%20-%20The%20dataflow%20model%20a%20practical%20approach%20to%20balancing%20correctness%2C%20latency%2C%20and%20cost%20in%20massive-scal.pdf) |
| 2018     | **PolarFS**          | `PolarFS: an ultra-low latency and failure resilient distributed file system for shared storage cloud database`                                  | [云原生文件系统](./paper/Cao%20et%20al.%20-%202018%20-%20PolarFS%20an%20ultra-low%20latency%20and%20failure%20resilien.pdf)                                                                |
| 2020     | **Delta Lake**       | `Delta lake: high-performance ACID table storage over cloud object stores`                                                                       | [数据湖存储](./paper/Armbrust%20et%20al.%20-%202020%20-%20Delta%20lake%20high-performance%20ACID%20table%20storage%20ov.pdf)                                                               |
| 2021     | **Lakehouse**        | `Lakehouse: A New Generation of Open Platforms for AI and Data Analytics`                                                                        | [湖仓一体架构](./paper/Armbrust%20et%20al.%20-%202021%20-%20Lakehouse%20A%20New%20Generation%20of%20Open%20Platforms%20that.pdf)                                                           |
| 2023     | **HTAP 综述**        | `HTAP 数据库关键技术综述`                                                                                                                        | [混合事务分析处理](./paper/Zhang%20Chao%2C%20Li%20Guoliang%2C%20Feng%20Jianhua%2C%20Zhang%20Jintao%20and%20ZHANG%20Chao%20-%202022%20-%20A%20Survey%20of%20Key%20HTAP%20Database%20Technologies.pdf)                                                             |
| 2024     | **云原生数据库综述** | `云原生数据库综述`                                                                                                                               | [云原生数据库](./paper/A%20Survey%20of%20Cloud-Native%20Databases.pdf)                                                                                                                                         |
| 2024     | **Iceberg**          | `Apache Iceberg: The Definitive Guide`                                                                                                           | [表格式标准](./paper/apache-iceberg-TDG_ER1.pdf)                                                                                                                                     |

## 5 环境搭建

Hadoop 环境配置指南和部署脚本

### 5.1 单节点集群部署（开发测试环境）

- [单节点集群配置指南](./env-setup/signle-node/single-node-cluster.md) - 完整的单节点 Hadoop 集群部署教程
- [软件学院专用配置](./env-setup/signle-node/single-node-cluster_se_school.md) - 针对软件学院环境的配置指南
- [Windows 环境配置](./env-setup/signle-node/single-node-cluster_windows.md) - Windows 系统下的 Hadoop 配置

### 5.2 多节点集群部署（作业环境）

- [多节点集群配置指南](./env-setup/multi-node/multi-node-cluster.md) - 多节点集群部署
- [多用户环境配置](./env-setup/multi-node/multi-user-setup.md) - 多用户共享集群配置
- [集群部署脚本](./env-setup/multi-node/cluster-setup-scripts/) - 自动化部署脚本集合

---
