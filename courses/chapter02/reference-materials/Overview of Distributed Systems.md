# Overview of Distributed Systems

## 1. Introduction

Distributed systems are an important component of modern computer science. With the rapid development of the Internet and the advent of the big data era, distributed systems have become the fundamental infrastructure for building large-scale applications [1]. From the search engines and social networks we use every day to e-commerce platforms, virtually all large-scale Internet services are built on distributed systems.

Understanding the fundamental concepts, core theories, and design principles of distributed systems is essential to mastering modern software architecture. This document provides a systematic knowledge framework organized according to the following logical structure.

### 1.1 Learning Path Design

1. **Foundational understanding**: Begin with the fundamental definitions and historical development of distributed systems.
2. **Problem identification**: Develop an in-depth understanding of the core challenges facing distributed systems.
3. **Theoretical foundations**: Master core theories such as the CAP theorem and BASE theory.
4. **Technical mechanisms**: Learn key technologies such as consensus algorithms and data sharding.
5. **Practical applications**: Understand how theory is applied in practice through representative system case studies.
6. **Knowledge integration**: Summarize the core concepts and develop a comprehensive body of knowledge.

### 1.2 Document Structure and Navigation

This document is organized according to a progressive learning sequence. The content of each chapter and its relationship to other chapters are as follows:

| Chapter | Main Content | Learning Objectives | Relationship to Other Chapters |
|------|----------|----------|------------------|
| **Chapter 1: Introduction** | Learning path design, document navigation, reading recommendations | Establish a learning framework and navigation guide | Provides guidance and direction for the entire learning process |
| **Chapter 2: Development History** | Historical development, technological evolution, key milestones, evolution of application scenarios | Establish a historical perspective and comprehensive understanding | Provides background and motivation for subsequent technical study |
| **Chapter 3: Fundamental Concepts and Characteristics** | System definitions, classification methods, core concepts, transparency, scalability | Establish a solid conceptual foundation | Provides a conceptual foundation and analytical framework for subsequent chapters |
| **Chapter 4: Core Challenges** | Network unreliability, clock synchronization, representative problems | Understand the nature of the problems | Provides the problem context for theoretical study in Chapter 5 |
| **Chapter 5: Core Theories** | CAP theorem, BASE theory, consistency models | Master the theoretical foundations | Guides understanding of the technical mechanisms in Chapter 6 |
| **Chapter 6: Core Mechanisms** | Consensus algorithms, data sharding, failure detection, and others | Learn the solutions | Applies the theories of Chapter 5 and prepares readers for the practical work in Chapter 7 |
| **Chapter 7: Distributed Systems Technology in Practice** | Storage, computing, consistency, communication, design patterns | Understand practical technologies | Integrates the theories and technologies of the preceding chapters |
| **Chapter 8: Knowledge Summary** | Review of core concepts, recommended learning paths | Systematize knowledge | Integrates the entire document into a comprehensive understanding |

### 1.3 Reading Recommendations

- **Beginners**: Read the chapters in sequence, focusing on conceptual understanding and everyday analogies.
- **Readers with prior knowledge**: Focus on the theoretical and technical material in Chapters 5-6.
- **Practice-oriented readers**: Focus on the system case studies in Chapter 7 to understand how theory is applied in real systems.

---

## 2. History of Distributed Systems Development

**Chapter introduction**:

This chapter reviews the historical development of distributed systems, from early centralized systems to modern cloud-native distributed architectures. Understanding the historical trajectory of technological evolution enables us to better appreciate the principles and design philosophy of contemporary distributed systems.

**Learning objectives**:

- Understand the developmental stages and technological evolution of distributed systems.
- Master the key historical milestones and their technological significance.
- Understand the driving forces behind technological evolution.
- Develop an understanding of trends in distributed systems development.

Distributed systems have evolved from **centralized systems** to **cloud-native distributed systems**, with each stage exhibiting its own technological characteristics and application scenarios.

### 2.1 Overview of Developmental Stages

### 2.1.1 Timeline of Distributed Systems Development

**Overview of the historical development of distributed systems:**

Distributed systems have evolved from centralized to cloud-native architectures, with each stage exhibiting specific technological characteristics and application scenarios. The following illustrations and table detail the characteristics of each developmental stage.

**Evolution of architectural complexity:**

```text
Simple ←———————————————————————————————————————————————————————————————→ Complex
        Centralized     Client-server     Primary-replica     Shared-nothing     Cloud-native distributed
```

**Evolution of scalability:**

```text
Low ←————————————————————————————————————————————————————————————————→ High
     Centralized     Client-server     Primary-replica     Shared-nothing     Cloud-native distributed
```

**Evolution of representative application scenarios:**

```text
1960s-1980s: Core banking systems, government data processing
1980s-1990s: Enterprise management systems, early Internet applications
1990s-2000s: E-commerce websites, online games, web portals
2000s-2010s: Search engines, social networks, big data processing
2010s-present: Cloud computing, Internet of Things, artificial intelligence, edge computing
```

### 2.1.2 Detailed Comparison of Developmental Stages

| Developmental Stage | Time Period | Core Characteristics | Representative Technologies | Representative Systems |
|----------|----------|----------|----------|----------|
| **Centralized systems** | 1960s-1980s | Single host, terminal access | Mainframes, minicomputers | IBM mainframe systems |
| **Client-server architecture** | 1980s-1990s | Two-tier architecture, network communication | TCP/IP, RPC | Early database systems |
| **Primary-replica architecture** | 1990s-2000s | Primary node coordinates, replica nodes execute | Primary-replica replication, load balancing | MySQL primary-replica replication |
| **Shared-nothing architecture** | 2000s-2010s | Independent nodes, horizontal scaling | Sharding, consistent hashing | Google MapReduce, Hadoop |
| **Cloud-native distributed architecture** | 2010s-present | Microservices, containerization, automation | Kubernetes 1.29.x, service mesh | Kubernetes, Istio 1.20.x |

### 2.2 Key Historical Milestones

**Important milestones in distributed systems development**:

| Year | Milestone | Technological Breakthrough | Significance |
|------|------------|----------|----------|
| **1969** | Creation of ARPANET | Packet-switched network | Foundation of the modern Internet and distributed communication |
| **1973** | Invention of Ethernet | Local area network technology | Made computer network connectivity possible |
| **1981** | Standardization of TCP/IP | Network protocol stack | Unified network communication standards |
| **1989** | Invention of the World Wide Web | HTTP protocol, HTML | Revolutionary breakthrough in distributed information systems |
| **1995** | Release of the Java language | "Write once, run anywhere" | Simplified distributed application development |
| **1999** | Founding of Google | Large-scale distributed search | Demonstrated the commercial value of distributed systems |
| **2003** | Google File System paper | Distributed file system | Ushered in the era of big data storage |
| **2004** | Publication of the MapReduce paper | Distributed computing framework | Made large-scale data processing possible |
| **2006** | Launch of Amazon Web Services | Cloud computing services | Commercialization of distributed systems as a service |
| **2008** | Open-source release of Hadoop | Open-source big data ecosystem | Reduced the barriers to using distributed systems |
| **2013** | Release of Docker | Containerization technology | Simplified distributed application deployment |
| **2014** | Open-source release of Kubernetes | Container orchestration platform | Automated distributed systems management |

### 2.3 Driving Forces of Technological Evolution

**Explosive growth in business requirements**:

```text
Evolution of data volume:
1990s: KB → MB (personal documents, small databases)
2000s: MB → GB (enterprise data, multimedia content)
2010s: GB → TB (big data, cloud storage)
2020s: TB → PB (Internet of Things, AI training data)

Evolution of user scale:
1990s: Hundreds of users (internal enterprise systems)
2000s: Tens of thousands of users (web portals, e-commerce platforms)
2010s: Tens of millions of users (social networks, mobile applications)
2020s: Billions of users (global Internet services)
```

**Maturation of technological infrastructure**:

| Technology Area | 1990s | 2000s | 2010s | 2020s |
|----------|-------|-------|-------|-------|
| **Network bandwidth** | 56K dial-up | 1M broadband | 100M fiber | 1G+ 5G |
| **Storage cost** | $10/MB | $1/GB | $0.1/GB | $0.02/GB |
| **CPU performance** | Single-core MHz | Single-core GHz | Multi-core GHz | Many-core + GPU |
| **Memory capacity** | 4-16MB | 256MB-1GB | 4-16GB | 64GB+ |
| **Virtualization** | None | VMware | Cloud virtual machines | Containers + K8s |

### 2.4 Evolution of Representative Application Scenarios

**Example of e-commerce system architecture evolution**:

```text
1990s - Static web pages:
[User] → [Web server] → [Static HTML files]

2000s - Dynamic websites:
[User] → [Web server] → [Application server] → [Database]

2010s - Distributed architecture:
[User] → [Load balancer] → [Web cluster] → [Application cluster] → [Database cluster]
                                                ↓
                                          [Cache cluster]

2020s - Microservices architecture:
[User] → [API gateway] → [User service] → [Order service] → [Payment service]
                              ↓                ↓                  ↓
                          [User DB]        [Order DB]         [Payment DB]
                              ↓                ↓                  ↓
                        [Message queue] ← [Event bus] → [Monitoring system]
```

### 2.5 Impact of Key Technological Breakthroughs

The development of distributed systems has been driven by key technological breakthroughs. These innovations have not only solved particular technical problems but, more importantly, have provided new ideas and solutions for the entire industry.

**1. Impact of Google's Three Landmark Papers** (2003-2006):

Google's three classic papers established the theoretical foundations of modern large-scale distributed systems:

- **GFS (Google File System)**: Addressed the problem of large-scale data storage.
  - Proposed design principles for distributed file systems.
  - Influenced the design of Hadoop HDFS.
  
- **MapReduce**: Made large-scale data processing possible.
  - Simplified the programming model for parallel computing.
  - Gave rise to the Hadoop MapReduce ecosystem.
  
- **BigTable**: Provided scalable structured data storage.
  - Inspired the design principles of NoSQL databases.
  - Influenced systems such as HBase and Cassandra.

**2. Contributions of the Open-Source Ecosystem** (2008-2015):

Contributions from the open-source community enabled distributed technologies to become widely adopted:

- **Establishment of the Hadoop ecosystem**
  - Reduced the barriers to big data processing.
  - Established a comprehensive technology stack.
  
- **Rise of NoSQL databases**
  - MongoDB, Redis, Cassandra, and others.
  - Addressed data storage requirements across different scenarios.
  
- **Widespread adoption of cloud computing platforms**
  - AWS, Azure, Alibaba Cloud, and others.
  - Provided infrastructure as a service.

**3. Containerization Revolution** (2013-present):

Container technology redefined application deployment and operations:

- **Docker simplified application packaging and deployment**
  - Addressed the "it works on my machine" problem.
  - Standardized the application delivery process.
  
- **Kubernetes enabled large-scale container orchestration**
  - Automated container deployment, scaling, and management.
  - Became the de facto standard for cloud-native applications.
  
- **Microservices architecture became mainstream**
  - Improved system maintainability and scalability.
  - Promoted the development of DevOps culture.

---

## 3. Fundamental Concepts and Characteristics of Distributed Systems

**Chapter introduction**:

This chapter establishes a foundational understanding of distributed systems, helping readers understand what a distributed system is and how it fundamentally differs from a traditional single-machine system. Through everyday analogies and comparative analysis, we will master the core characteristics and fundamental concepts of distributed systems.

**Learning objectives**:

- Understand the fundamental definition and core concepts of distributed systems.
- Master the key characteristics of distributed systems.
- Understand the differences and relationships between distributed systems and single-machine systems.
- Develop an initial understanding of the complexity of distributed systems.

**Content overview**:

- 2.1 Fundamental definition: Understand the core concepts of distributed systems through a banking system analogy.
- 2.2 Key characteristics: The six core characteristics of distributed systems and their technical implementation.
- 2.3 System classification: Classification by architectural pattern, geographical distribution, and degree of coupling.
- 2.4 In-depth analysis of core concepts: Theoretical foundations and implementation challenges of transparency and scalability.
- 2.5 Representative application scenarios: Distributed systems in Internet services and enterprise applications.
- 2.6 System comparison: Comprehensive comparison of distributed systems and single-machine systems.

### 3.1 Fundamental Definition

A distributed system consists of multiple independent computing nodes connected through a network that cooperate to accomplish a common task [2]. From the user's perspective, the entire system operates as if it were a single computer.

**Banking system analogy**: Understanding distributed system architecture

#### 3.1.1 Architectural Comparison Diagrams

**Single-machine system architecture:**

```text

       Client
          ↓
   ┌─────────────┐
   │    Bank     │  ← Single point of failure risk
   │   server    │  ← Performance bottleneck
   └─────────────┘
          ↓
   ┌─────────────┐
   │  Database   │
   └─────────────┘
```

**Distributed system architecture:**

```text

                       Client
                          ↓
                   ┌─────────────┐  Load balancer
                   │   Router    │ ← Request distribution
                   └─────────────┘
                          ↓
   ┌──────────────┬──────────────┬──────────────┐
   │    Node A    │    Node B    │    Node C    │ ← Horizontal scaling
   │  Beijing DC  │ Shanghai DC  │ Shenzhen DC  │ ← Geographic distribution
   └──────────────┴──────────────┴──────────────┘
          ↓              ↓              ↓
   ┌──────────────┬──────────────┬──────────────┐
   │  Database A  │  Database B  │  Database C  │ ← Data replication
   └──────────────┴──────────────┴──────────────┘
          ↑              ↑              ↑
          └──────────────┼──────────────┘
                         ↓
                Data synchronization network
```

**Analysis of core differences**:

| Dimension | Single-Machine System | Distributed System | Key Advantage |
|------|----------|------------|----------|
| **Impact of failures** | A single point of failure renders the entire system unavailable | Failure of some nodes does not affect overall service | High availability |
| **Performance scaling** | Vertical scaling (upgrading hardware) | Horizontal scaling (adding nodes) | Theoretically unlimited scalability |
| **Geographic distribution** | Centralized at a single location | Can be distributed worldwide | Proximity to users, reducing latency |
| **Data security** | Single storage location | Redundant storage with multiple replicas | Greater data security |

#### 3.1.2 Analysis of Fundamental Distributed Systems Concepts

Through the banking system analogy, we can gain a deeper understanding of several core concepts of distributed systems:

**1. The concept of a Node**:

In a banking system, each data center is a node. Nodes exhibit the following characteristics:

- **Independence**: Each node has its own computing, storage, and networking resources.
- **Autonomy**: A node can independently process some business logic.
- **Cooperation**: Nodes must coordinate and cooperate to accomplish complex tasks.

**Theoretical significance**: Nodes are the fundamental building blocks of distributed systems. System reliability and performance depend largely on how nodes are designed and managed.

**2. Importance of Network Communication**:

Dedicated connections between banking data centers illustrate the critical role of network communication:

- **Message passing**: Nodes exchange information and data over a network.
- **Protocol standards**: Common communication protocols are required to ensure interoperability.
- **Network partitions**: Network failures may prevent nodes from communicating with one another.

**Theoretical significance**: The network is the "nervous system" of a distributed system. Network reliability and performance directly influence the behavior of the entire system.

**3. Distributed State Management**:

The synchronization of bank account balances illustrates the complexity of distributed state management:

- **State consistency**: All nodes should have a consistent view of the same data.
- **State synchronization**: Data changes must be propagated to relevant nodes in a timely manner.
- **Conflict resolution**: Concurrent modifications may result in data conflicts.

**Theoretical significance**: State management is one of the most fundamental challenges of distributed systems and directly affects system correctness.

### 3.2 Key Characteristics of Distributed Systems

| Characteristic | Meaning | Banking System Example | Technical Implementation |
|------|------|-------------|----------|
| **Multiple independent nodes** | The system comprises multiple physical or virtual machines | Multiple data centers, each capable of independently processing business operations | Cluster deployment, node management |
| **Network communication** | Nodes exchange messages over a network | Data centers synchronize account balances through dedicated connections | TCP/IP, message queues, RPC |
| **Cooperative operation** | Nodes coordinate and cooperate to accomplish overall tasks | Interbank transfers require coordination among multiple banking systems | Distributed protocols, workflow engines |
| **Transparency** | Users are unaware of the distributed nature of the system | Customers do not need to know where their data is stored | Load balancing, unified interfaces |
| **Scalability** | System capacity increases by adding nodes | Opening new branches extends the service coverage | Horizontal scaling, elastic scaling |
| **Fault tolerance** | Failure of some nodes does not affect overall service | Failure of one branch does not affect other branches | Redundant backups, failover |

Having understood the fundamental characteristics of distributed systems, we need to further explore their diversity. Depending on the classification criteria, distributed systems can be divided into various types, each with specific application scenarios and technical characteristics.

### 3.3 Classification of Distributed Systems

#### 3.3.1 Classification by Architectural Pattern

**1. Client-Server Pattern (Client-Server)**:

```text
Architecture diagram:
┌──────────┐    Request    ┌──────────┐
│ Client 1 │ ────────────→ │          │
├──────────┤               │  Server  │
│ Client 2 │ ────────────→ │          │
├──────────┤               │          │
│ Client 3 │ ────────────→ │          │
└──────────┘    Response   └──────────┘
```

- **Characteristics**: Centralized service, with clients actively initiating requests.
- **Application scenarios**: Web applications, database systems, file servers.
- **Advantages**: Simple management, good security.
- **Disadvantages**: The server becomes a bottleneck, with a single point of failure risk.

**2. Peer-to-Peer Pattern (Peer-to-Peer, P2P)**:

```text
Architecture diagram:
┌─────────┐          ┌─────────┐
│ Node A  │←───────→ │ Node B  │
└─────────┘          └─────────┘
     ↑                    ↑
     │                    │
     ↓                    ↓
┌─────────┐          ┌─────────┐
│ Node C  │←───────→ │ Node D  │
└─────────┘          └─────────┘
```

- **Characteristics**: Decentralization, with nodes having equal status.
- **Application scenarios**: File sharing (BitTorrent), blockchain, distributed computing.
- **Advantages**: High availability and strong scalability.
- **Disadvantages**: Complex management and difficulty ensuring security.

**3. Hybrid Pattern (Hybrid)**:

```text
Architecture diagram:
                ┌────────────────┐
                │ Central server │ ← Indexing and coordination
                └────────────────┘
                         ↓
          ┌─────────┬─────────┬─────────┐
          │ Node A  │ Node B  │ Node C  │ ← P2P data transmission
          └─────────┴─────────┴─────────┘
               ↑         ↑         ↑
               └─────────┼─────────┘
                         ↓
                 Direct data exchange
```

- **Characteristics**: Combines the advantages of centralization and decentralization.
- **Application scenarios**: Skype, modern CDN systems.
- **Advantages**: Balances performance and management complexity.

**Theoretical basis for selecting architectural patterns**:

Selecting an appropriate architectural pattern requires considering the following theoretical factors:

1. **Impact of the CAP theorem**:
   - **Client-Server**: Generally prioritizes consistency (C) and partition tolerance (P).
   - **P2P**: Tends to prioritize availability (A) and partition tolerance (P).
   - **Hybrid**: Can be adjusted flexibly according to specific requirements.

2. **Network effects and scalability**:
   - **Centralized architecture**: Scalability is limited by the processing capacity of the central node.
   - **Decentralized architecture**: Theoretically offers greater scalability, but increases management complexity.
   - **Hybrid architecture**: Seeks a balance between scalability and management complexity.

3. **Failure models and fault tolerance**:
   - **Byzantine failures**: P2P systems must account for malicious nodes.
   - **Fail-stop failures**: Client-Server systems primarily account for node crashes.
   - **Network partitions**: All architectural patterns must address network partition problems.

#### 3.3.2 Classification by Geographic Distribution

| Classification | Coverage | Network Latency | Representative Applications | Technical Characteristics |
|------|----------|----------|----------|----------|
| **Local area network distributed systems** | A single building or campus | < 1ms | Internal enterprise systems, cluster computing | High bandwidth, low latency, reliable networks |
| **Metropolitan area network distributed systems** | A single city | 1-10ms | City-level services, edge computing | Moderate latency, network partitions must be considered |
| **Wide area network distributed systems** | Across regions and countries | 10-300ms | Global services, CDN | High latency, unstable networks |

#### 3.3.3 Classification by Degree of Coupling

**1. Tightly coupled systems**:

- **Characteristics**: Frequent communication between nodes, shared clocks and memory.
- **Examples**: Multiprocessor systems, clustered databases.
- **Suitable scenarios**: High-performance computing, real-time systems.

**2. Loosely coupled systems**:

- **Characteristics**: Relatively independent nodes communicating through messages.
- **Examples**: Microservices architecture, distributed storage.
- **Suitable scenarios**: Internet applications, large-scale systems.

Having explored the classification of distributed systems, we need to understand two core concepts of distributed system design in greater depth: transparency and scalability. These concepts are not only important characteristics of distributed systems but also major objectives and challenges of system design.

### 3.4 In-Depth Analysis of Core Concepts

#### 3.4.1 Transparency

**Definition**: Users and applications can use the system without needing to understand its distributed nature.

**Detailed Explanation of Transparency Types**:

| Type of Transparency | Meaning | Implementation Technologies | Practical Example |
|------------|------|----------|----------|
| **Access transparency** | Conceals differences in data representation and access methods | Unified APIs, middleware | Database connection pools |
| **Location transparency** | Conceals the physical location of resources | DNS, load balancing | CDN content delivery |
| **Migration transparency** | Conceals the process of moving resources | Virtualization, container orchestration | Kubernetes Pod scheduling |
| **Relocation transparency** | Conceals the movement of resources while they are in use | Dynamic routing, proxies | Database primary-replica failover |
| **Replication transparency** | Conceals the existence of multiple copies of resources | Consistency protocols, synchronization mechanisms | Redis primary-replica replication |
| **Concurrency transparency** | Conceals the effects of concurrent access by multiple users | Locking mechanisms, transaction processing | Database ACID properties |
| **Failure transparency** | Conceals component failures and recovery processes | Redundant design, failover | High availability of cloud services |

**Theoretical Significance and Implementation Challenges of Transparency**:

Transparency is one of the fundamental objectives of distributed system design, but its implementation presents numerous theoretical and practical challenges:

1. **Trade-off between transparency and performance**:
   - **Theoretical tension**: Complete transparency may conceal important performance information.
   - **Practical consideration**: Users sometimes need to understand system state to optimize their usage.
   - **Solution**: Provide configurable levels of transparency.

2. **Layers of transparency**:
   - **Application-layer transparency**: Conceals distributed complexity from end users.
   - **Middleware transparency**: Conceals underlying distributed implementation details from application developers.
   - **System-layer transparency**: Provides system administrators with a unified management interface.

3. **Technical challenges in implementing transparency**:
   - **State synchronization**: How to ensure data consistency while maintaining transparency.
   - **Failure handling**: How to ensure service continuity without exposing internal failures.
   - **Performance optimization**: How to implement efficient distributed operations behind transparent interfaces.

#### 3.4.2 Scalability

**Three Dimensions of Scalability**:

1. **Size Scalability**
   Number of users: 100 → 1,000 → 10,000 → 1,000,000
   Data volume:     GB → TB → PB → EB

2. **Geographic Scalability**  
   Coverage: Local → City → Country → Global
   Latency requirements: <1ms → <10ms → <100ms → <500ms

3. **Administrative Scalability**
   Administrative domains: Single organization → Multiple departments → Multiple companies → Multiple countries
   Complexity: Simple → Moderate → Complex → Extremely complex

**Comparison of Scaling Strategies**:

| Scaling Method | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
|----------|---------------------|---------------------|
| **Implementation method** | Upgrade the hardware configuration of a single machine | Add more machine nodes |
| **Cost characteristics** | Inexpensive initially, expensive later | Complex initially, economical later |
| **Scaling limit** | Constrained by physical hardware limitations | Theoretically unlimited scalability |
| **Technical complexity** | Simple, no architectural changes required | Complex, requires distributed design |
| **Representative applications** | Traditional databases, monolithic applications | Cloud computing, microservices architectures |

**Theoretical Foundations and Design Principles of Scalability**:

Scalability is a fundamental advantage of distributed systems. Its implementation requires adherence to a series of theoretical principles:

1. **Implications of Amdahl's Law**:
   - **Theoretical statement**: System performance improvements are limited by the portion that cannot be parallelized.
   - **Distributed applications**: Identify and minimize sequential bottlenecks within the system.
   - **Design guidance**: Prioritize parallelization of computational tasks that account for the largest share of processing.

2. **Theoretical conditions for linear scalability**:
   - **Stateless design**: Nodes do not share mutable state.
   - **Data sharding**: Distribute data appropriately across different nodes.
   - **Load balancing**: Ensure that workloads are distributed evenly among nodes.
   - **Communication minimization**: Reduce coordination overhead between nodes.

3. **Theoretical limitations of scalability**:
   - **Coordination overhead**: Increasing the number of nodes raises coordination costs.
   - **Data consistency**: Strong consistency requirements constrain scalability.
   - **Network latency**: Physical limitations arising from geographic distribution.
   - **Management complexity**: Management challenges arising from growth in system size.

4. **Scalability design patterns**:
   - **Divide and conquer**: Decompose a large problem into smaller problems that can be processed independently.
   - **Caching strategies**: Reduce pressure on backend systems through multilevel caching.
   - **Asynchronous processing**: Decouple system components using message queues.
   - **Elastic scaling**: Dynamically adjust system resources according to workload.

Theoretical concepts can be better understood when combined with practical applications. Next, we examine specific application scenarios to see how distributed systems apply these concepts and characteristics in the real world.

### 3.5 Representative Application Scenarios

#### 3.5.1 Internet Service Scenarios

**1. E-Commerce Platform Architecture**:

```text
User layer:
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│  Mobile app   │ │  Web browser  │ │   Mini app    │
└───────────────┘ └───────────────┘ └───────────────┘
        ↓                 ↓                 ↓
┌───────────────────────────────────────────────────┐
│                 API gateway layer                 │ ← Unified entry point
└───────────────────────────────────────────────────┘
        ↓                 ↓                 ↓
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│ User service  │ │Product service│ │ Order service │ ← Microservices layer
└───────────────┘ └───────────────┘ └───────────────┘
        ↓                 ↓                 ↓
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│    User DB    │ │  Product DB   │ │   Order DB    │ ← Data storage layer
└───────────────┘ └───────────────┘ └───────────────┘
```

**2. Social Networking Systems**:

| Functional Module | Distributed Systems Challenge | Solution | Technology Selection |
|----------|------------|----------|----------|
| **User relationships** | Storage of massive volumes of relationship data | Graph databases, sharded storage | Neo4j, distributed graph computing |
| **Content delivery** | Real-time access for users worldwide | CDN, edge computing | CloudFlare, AWS CloudFront |
| **Message push notifications** | Stringent real-time requirements | Message queues, persistent connections | Kafka, WebSocket |
| **Recommendation algorithms** | Large-scale machine learning | Distributed computing frameworks | Spark, TensorFlow |

#### 3.5.2 Enterprise Application Scenarios

**1. Financial Transaction Systems**:

```text
Distributed processing of the transaction workflow:
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│Transaction req. │ →  │   Risk check    │ →  │ Funds transfer  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
          ↓                      ↓                      ↓
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│    Order DB     │    │     Risk DB     │    │    Account DB   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
          ↓                      ↓                      ↓
┌───────────────────────────────────────────────────────────────┐
│              Distributed transaction coordinator              │ ← Ensures consistency
└───────────────────────────────────────────────────────────────┘
```

**Key Requirements**:

- **Consistency**: Strong consistency; data inconsistency must not occur.
- **Availability**: Availability requirements of 99.99% or higher.
- **Performance**: Millisecond-level response times.
- **Security**: Multilayer security protection and audit trails.

**2. Internet of Things (IoT) Systems**:

```text
Device layer → Edge layer → Cloud layer
┌───────────────┐    ┌──────────────────┐    ┌────────────────────┐
│    Sensors    │ →  │   Edge gateway   │ →  │  Cloud processing  │
│   Actuators   │    │ Local processing │    │ Big data analytics │
└───────────────┘    └──────────────────┘    └────────────────────┘
```

**Distributed Characteristics**:

- **Geographic distribution**: Devices are distributed worldwide.
- **Heterogeneity**: Different types of devices and protocols.
- **Real-time operation**: Some scenarios require real-time responses.
- **Scale**: Connection management for billions of devices.

#### 3.5.3 Theoretical Analysis and Design Principles for Application Scenarios

By analyzing different application scenarios, we can derive general principles for distributed system design:

1. **Requirements-driven architectural selection**:
   - **Internet services**: Prioritize availability and scalability; eventual consistency is acceptable.
   - **Financial systems**: Prioritize consistency and security, with stringent performance requirements.
   - **IoT systems**: Prioritize real-time operation and edge processing capabilities.

2. **Manifestations of the CAP theorem in practical scenarios**:
   - **E-commerce platforms**: Choose availability (A) during promotional periods and ensure consistency (C) during normal operations.
   - **Financial transactions**: Always prioritize consistency (C), improving availability through redundancy.
   - **Social networks**: Prioritize availability (A) and adopt eventual consistency models.

3. **Trade-offs in technology selection**:
   - **Data volume**: Determines the choice of storage and computing architectures.
   - **Concurrency requirements**: Influence the system's concurrency control strategy.
   - **Latency sensitivity**: Determines caching strategies and data distribution schemes.
   - **Consistency requirements**: Influence the choice of distributed protocols.

4. **Evolutionary architectural design**:
   - **Initial stage**: Start with a simple architecture and avoid overengineering.
   - **Growth stage**: Gradually introduce distributed components according to identified bottlenecks.
   - **Mature stage**: Establish a comprehensive distributed systems ecosystem.

### 3.6 Comparison of Distributed Systems and Single-Machine Systems

| Dimension | Single-Machine Systems | Distributed Systems | Key Difference |
|------|---------|-----------|----------|
| **Hardware resources** | CPU, memory, and storage of a single machine | Aggregated resources of multiple machines | Resource pooling versus fixed resources |
| **Impact of failures** | A single point of failure renders the entire system unavailable | Failure of some nodes does not affect overall service | Fault isolation capabilities |
| **Scalability** | Vertical scaling (hardware upgrades) | Horizontal scaling (adding nodes) | Scaling cost and flexibility |
| **Complexity** | Relatively simple, centralized management | Must address networking, concurrency, consistency, and other issues | Exponential growth in management complexity |
| **Performance bottlenecks** | Limited by single-machine hardware | Theoretically unlimited scalability | The network becomes a new bottleneck |
| **Data consistency** | Inherently strongly consistent | Requires additional mechanisms to ensure consistency | Consistency versus performance trade-off |
| **Development cost** | Simple development, easy debugging | Complex development, difficult debugging | High barrier to distributed system design |
| **Operations and maintenance cost** | Simple operations, centralized monitoring | Complex operations, requiring distributed monitoring | Increased complexity of operational tools and processes |

**Architecture Selection Decision Matrix**:

| Business Characteristics | Recommended Architecture | Rationale |
|----------|----------|------|
| **Users < 10,000, data volume < 100GB** | Single-machine system | Low cost, rapid development, meets requirements |
| **Users 10,000–100,000, data volume 100GB-1TB** | Single machine + cache | Moderate optimization, postpones distributed complexity |
| **Users 100,000–1,000,000, data volume 1-10TB** | Distributed system | Horizontal scaling must be considered |
| **Users > 1,000,000, data volume > 10TB** | Large-scale distributed system | A distributed architecture must be adopted |

---

## 4. Core Challenges of Distributed Systems

**Chapter introduction**:

Having understood the fundamental concepts of distributed systems, we need to examine their core challenges in greater depth. These challenges are not merely technical problems but fundamental constraints on distributed system design. Understanding them helps us appreciate the design motivations behind the theories and technical solutions in subsequent chapters.

**Learning objectives**:

- Understand the fundamental challenges arising from network unreliability.
- Master clock synchronization problems and their solutions.
- Understand representative problems in distributed systems and their complexity.
- Establish a problem-oriented foundation for studying theories such as the CAP theorem.

**Content overview**:

- 3.1 Network unreliability: Infrastructure challenges such as network latency, partitions, and message loss.
- 3.2 Clock synchronization problems: Synchronization challenges involving physical and logical clocks.
- 3.3 Core application-layer challenges: Distributed transactions, distributed locks, load distribution, failure handling, and other application-layer challenges.

Although distributed systems can overcome the limitations of single-machine systems, they also introduce new complexities. These challenges are fundamental problems that must be addressed in distributed system design and implementation.

### 4.1 Network Unreliability

Networks are the foundation of distributed systems, but networks themselves are unreliable, creating fundamental challenges for system design.

#### 4.1.1 Types of Network Problems

| Problem Type | Specific Manifestation | Impact | Mitigation Strategy |
|----------|----------|------|----------|
| **Network latency** | Uncertain message transmission times | Unpredictable response times | Timeout mechanisms, asynchronous processing |
| **Network partitions** | Nodes cannot communicate with one another | The system is divided into multiple subsystems | Partition-tolerant design |
| **Message loss** | Network packets are lost during transmission | Data inconsistency, failed operations | Retransmission mechanisms, acknowledgment mechanisms |
| **Message reordering** | Messages arrive in a different order from that in which they were sent | State inconsistency | Sequence numbers, vector clocks |
| **Message duplication** | The same message is received multiple times | Duplicate operations, data errors | Idempotent design, deduplication mechanisms |

#### 4.1.2 In-Depth Analysis of Network Partitions

**Illustration of a network partition scenario**:

**Normal network state:**

```text
     Data Center A          Data Center B          Data Center C
   ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
   │   Node A1    │←—————→│   Node B1    │←—————→│   Node C1    │
   │   Node A2    │       │   Node B2    │       │   Node C2    │
   └──────────────┘       └──────────────┘       └──────────────┘
           ↑                      ↑                      ↑
           └──────────────────────┼──────────────────────┘
                    Full network connectivity
```

**Occurrence of a network partition:**

```text
     Data Center A          Data Center B          Data Center C
   ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
   │   Node A1    │   ✗   │   Node B1    │←—————→│   Node C1    │
   │   Node A2    │       │   Node B2    │       │   Node C2    │
   └──────────────┘       └──────────────┘       └──────────────┘
           ↑                      ↑                      ↑
           │                      └──────────────────────┘
           │                          Partition 2 (B-C)
           │
     Partition 1 (A)
```

**Result**: The system is divided into two independent partitions.

- **Partition 1**: Contains only Data Center A, which cannot communicate with other nodes.
- **Partition 2**: Contains Data Centers B and C, which can communicate normally with each other.

**Comparison of partition-tolerance strategies**:

| Strategy Type | Partition 1 (A) | Partition 2 (B-C) | Advantages | Disadvantages |
|----------|-----------|-------------|------|------|
| **Strategy 1: Suspend service (CP strategy)** | ❌ Suspend all services | ❌ Suspend all services | ✅ Guarantees data consistency | ❌ The entire system becomes unavailable |
| **Strategy 2: Continue service (AP strategy)** |✅ Continue providing service |✅ Continue providing service |✅ The system remains available | ❌ Data inconsistency may occur |
| **Strategy 3: Majority strategy (practical CP)** | ❌ Insufficient nodes; suspend service |✅ More than half of the nodes; continue service |✅ Balances consistency and availability | ⚠️ The minority partition becomes unavailable |

**Impact of partitions on the system**:

1. **Data consistency problems**: Different data versions may emerge on opposite sides of a partition, potentially causing data inconsistency.
2. **Service availability problems**: Decisions must be made about which services continue operating and which are suspended.
3. **Split-brain problems**: Multiple partitions may each consider themselves the primary partition, potentially causing the system to enter an inconsistent state.

### 4.2 Clock Synchronization Problems

In distributed systems, the clocks of different nodes may not be synchronized, creating challenges for event ordering and consistency guarantees.

#### 4.2.1 Clock Types and Associated Problems

| Clock Type | Characteristics | Problems | Application Scenarios |
|----------|------|------|----------|
| **Physical clock** | Reflects actual time | Clock drift, lack of synchronization | Logging, performance monitoring |
| **Logical clock** | Reflects event ordering | Cannot determine actual time intervals | Causal relationships, event ordering |
| **Vector clock** | Captures concurrency relationships | High space overhead | Version control, conflict detection |

#### 4.2.2 Lamport Logical Clocks

Lamport logical clocks are an important mechanism for establishing causal relationships between events in distributed systems [4]. They assign logical timestamps to events to satisfy causal ordering without relying on physical clock synchronization.

##### 4.2.2.1 Algorithm Rules and Fundamental Principles

**Core idea**: Use logical timestamps to capture causal relationships between events in distributed systems, ensuring that causally related events have increasing timestamps.

**Algorithm rules**:

| Event Type | Update Rule | Mathematical Expression | Operating Mechanism |
|----------|----------|----------|----------|
| **Local event** | Increment the clock | `LC_i = LC_i + 1` | Records internal process state changes |
| **Send message** | Increment the clock and attach a timestamp | `LC_i = LC_i + 1; msg.ts = LC_i` | Propagates the sender's logical time |
| **Receive message** | Synchronize and increment the clock | `LC_i = max(LC_i, msg.ts) + 1` | Synchronizes the receiver's time with the sender's time |

##### 4.2.2.2 Worked Example of the Operating Principle

**Scenario description**: Message passing and clock synchronization among three processes, P1, P2, and P3.

| Time Point | Process P1 | Process P2 | Process P3 | Message Passing |
|--------|---------|---------|---------|----------|
| t1     | [1] Local event | [1] Local event | [1] Local event | - |
| t2     | [2] Send m1 | - | - | P1 → P2 (m1, ts=2) |
| t3     | - | [3] Receive m1 | [2] Local event | - |
| t4     | [4] Local event | [3] Send m2 | [4] Receive m2 | P2 → P3 (m2, ts=3) |
| t5     | [5] Send m3 | - | - | P1 → P3 (m3, ts=5) |
| t6     | - | - | [6] Receive m3 | - |

**Key observations**:

- When P2 receives m1: `LC_2 = max(1, 2) + 1 = 3`
- When P3 receives m2: `LC_3 = max(2, 3) + 1 = 4`  
- When P3 receives m3: `LC_3 = max(4, 5) + 1 = 6`

##### 4.2.2.3 Analysis of Causal Relationships

**Verification of the Happens-Before relationship**:

| Event Pair | Relationship Type | Clock Verification | Causal Property |
|--------|----------|----------|----------|
| P1[1] → P1[2] | Same-process ordering | 1 < 2 ✅ | Intra-process causality |
| P1[2] → P2[3] | Message passing | 2 < 3 ✅ | Cross-process causality |
| P2[3] → P3[4] | Message passing | 3 < 4 ✅ | Cross-process causality |
| P1[4] → P1[5] | Same-process ordering | 4 < 5 ✅ | Intra-process causality |
| P1[5] → P3[6] | Message passing | 5 < 6 ✅ | Cross-process causality |

**Identification of concurrent events**:

| Event Pair | Concurrency Relationship | Clock Value Comparison | Basis for Determination |
|--------|----------|------------|----------|
| P1[1] ‖ P2[1] ‖ P3[1] | Concurrent | All equal to 1 | Initial state, no causal relationship |
| P1[4] ‖ P2[3] | Concurrent | 4 vs 3 | Different processes, no message passing |
| P2[3] ‖ P3[2] | Concurrent | 3 vs 2 | Different processes, no message passing |

**⚠️ Important note**: Equality of clock values is not equivalent to concurrency. For example, P1[4] and P3[4] have identical clock values but are still concurrent events.

##### 4.2.2.4 Formal Mathematical Definitions

**Definition 1 (Happens-Before Relationship)**:
For events $a$ and $b$, $a \rightarrow b$ ($a$ happens-before $b$) if and only if:

1. **Intra-process ordering**: $a$ and $b$ occur within the same process, and $a$ occurs before $b$.
2. **Message passing**: $a$ is a send event and $b$ is the corresponding receive event.  
3. **Transitivity**: There exists an event $c$ such that $a \rightarrow c$ and $c \rightarrow b$.

**Definition 2 (Lamport Timestamp Property)**:
The logical clock function $C$ maps each event $e$ to a timestamp $C(e)$, satisfying the clock condition:
$$a \rightarrow b \Rightarrow C(a) < C(b)$$

**Definition 3 (Concurrency Relationship)**:
Two events $a$ and $b$ are concurrent (denoted by $a \parallel b$) if and only if:
$$\neg(a \rightarrow b) \land \neg(b \rightarrow a)$$

**Algorithm implementation**:

| Operation Type | Algorithm Step | Mathematical Expression |
|----------|----------|------------|
| **Initialization** | Each process $P_i$ maintains a logical clock | $LC_i = 0$ |
| **Local event** | Increment the clock | $LC_i := LC_i + 1$ |
| **Send message** | Increment the clock and attach a timestamp | $LC_i := LC_i + 1; \mathrm{send}(m, LC_i)$ |
| **Receive message** | Synchronize the clock | $LC_i := \max(LC_i, LC_m) + 1$ |

**Theorem (Clock Correctness)**:
If event $a$ happens-before event $b$, then $C(a) < C(b)$.

**Note**: The converse does not hold; that is, $C(a) < C(b)$ does not imply $a \rightarrow b$.

**Clock Condition**:
$$\forall a, b: a \rightarrow b \Rightarrow C(a) < C(b)$$

**Note**: The converse does not hold; that is, $C(a) < C(b)$ does not imply $a \rightarrow b$.

---

Network unreliability and clock synchronization problems constitute the infrastructure-level challenges of distributed systems. They are inherent and unavoidable problems in distributed environments. Beyond these fundamental challenges, distributed systems face increasingly complex and diverse challenges at the application layer.

### 4.3 Core Application-Layer Challenges

Beyond fundamental challenges such as network unreliability and clock synchronization, distributed systems face more complex challenges at the application layer. This section introduces four core challenges: consistency in distributed transactions, concurrency control using distributed locks, balanced load distribution, and reliability in failure handling. These interconnected challenges collectively constitute the fundamental problems that distributed system design must address.

#### 4.3.1 Distributed Transactions

Distributed transactions are among the most complex problems in distributed systems. They require operations executed across multiple nodes to satisfy the ACID properties.

##### 4.3.1.1 Problem Description and Challenges

**Core problem**: In a distributed environment, how can operations spanning multiple nodes be guaranteed to either all succeed or all fail?

**Principal challenges**:

| Challenge | Single-Machine Environment | Distributed Environment | Impact |
|------|----------|------------|------|
| **Network failures** | Absent | Communication between nodes may fail | Impossible to determine whether an operation succeeded |
| **Node failures** | Failure of the entire system | Failure of some nodes | Partial failures must be handled |
| **Concurrency control** | Local locking mechanisms | Cross-node lock coordination | Increased complexity of deadlock detection |
| **Data consistency** | Local constraint checking | Cross-node constraint validation | Difficulty maintaining consistency |

##### 4.3.1.2 Mathematical Definitions of ACID Properties

**Definition 3 (Distributed Transaction)**:
Let a distributed transaction $T$ contain operations on a set of nodes $N = \{n_1, n_2, \ldots, n_k\}$, with the set of operations denoted by $O = \{o_1, o_2, \ldots, o_m\}$. Then:

**Atomicity**:
$$\mathrm{commit}(T) \Rightarrow \forall o_i \in O: \mathrm{executed}(o_i) = \text{true}$$
$$\mathrm{abort}(T) \Rightarrow \forall o_i \in O: \mathrm{executed}(o_i) = \text{false}$$

*Illustrative example*: During a bank transfer, debiting account A and crediting account B must both succeed or both fail. Money must not be deducted from A without being received by B.

**Consistency**:
$$\forall T: \mathrm{valid_state}(\mathrm{before}(T)) \land \mathrm{commit}(T) \Rightarrow \mathrm{valid_state}(\mathrm{after}(T))$$

*Illustrative example*: The sum of all account balances remains unchanged before and after a transfer, and no account balance may be negative.

**Isolation**:
For concurrent transactions $T_i$ and $T_j$:
$$\mathrm{effect}(T_i \parallel T_j) = \mathrm{effect}(\mathrm{serial}(T_i, T_j)) \lor \mathrm{effect}(\mathrm{serial}(T_j, T_i))$$

*Illustrative example*: When two people simultaneously transfer money into the same account, the final result should be equivalent to executing the two transfers sequentially in some order.

**Durability**:
$$\mathrm{commit}(T) \Rightarrow \forall \text{failure} \in \mathrm{tolerable_failures}: \mathrm{persistent}(\mathrm{effects}(T))$$

*Illustrative example*: After a successful transfer, the transaction record must not be lost even if the banking system restarts or experiences a failure.

##### 4.3.1.3 Challenges of Implementing ACID Properties in Distributed Environments

| ACID Property | Single-Machine Implementation | Distributed Challenge | Solution |
|-----------|----------|------------|----------|
| **Atomicity** | Database transaction logs | Coordination of cross-node operations | Two-phase commit (2PC) |
| **Consistency** | Constraint checking | Distributed constraint validation | Distributed locks, consensus algorithms |
| **Isolation** | Locking mechanisms | Distributed concurrency control | Distributed locks, timestamp ordering |
| **Durability** | Persistent storage | Cross-node data persistence | Distributed replication |

##### 4.3.1.4 Two-Phase Commit Protocol

**Definition 4 (Two-Phase Commit, 2PC)**:
Let the coordinator be $C$, the set of participants be $P = \{p_1, p_2, \ldots, p_n\}$, and the transaction be $T$:

**Phase One (Prepare Phase)**:
$$\forall p_i \in P: C \rightarrow p_i: \mathrm{PREPARE}(T)$$
$$\forall p_i \in P: p_i \rightarrow C: \text{vote}_i \in \{\text{YES}, \text{NO}\}$$

**Decision rule**:
$$\mathrm{decision} = \begin{cases}
\mathrm{COMMIT} & \text{if } \forall i: \mathrm{vote}_i = \mathrm{YES} \\
\mathrm{ABORT} & \text{if } \exists i: \mathrm{vote}_i = \mathrm{NO}
\end{cases}$$

**Phase Two (Commit Phase)**:
$$\forall p_i \in P: C \rightarrow p_i: \mathrm{decision}$$

**2PC correctness conditions**:

1. **Agreement**: $\forall p_i, p_j \in P: \mathrm{final_state}(p_i) = \mathrm{final_state}(p_j)$
2. **Validity**: $\mathrm{decision} = \mathrm{COMMIT} \Rightarrow \forall p_i: \mathrm{vote}_i = \mathrm{YES}$

##### 4.3.1.5 Two-Phase Commit Protocol Workflow

**Two-phase commit (2PC) flowchart:**

```text

                    Coordinator
                           │
                    ┌─────────────┐
                    │  Begin transaction│
                    └─────────────┘
                           │
                    ┌─────────────┐
                    │ Phase 1: Prepare│
                    └─────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   Participant A            Participant B            Participant C
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ PREPARE(T)  │    │ PREPARE(T)  │    │ PREPARE(T)  │
│ Execute, no commit│    │ Execute, no commit│    │ Execute, no commit│
└─────────────┘    └─────────────┘    └─────────────┘
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │   YES   │        │   YES   │        │   YES   │
   └─────────┘        └─────────┘        └─────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌─────────────┐
                    │ Collect all votes│
                    │ Decision: COMMIT│
                    └─────────────┘
                           │
                    ┌─────────────┐
                    │ Phase 2: Commit│
                    └─────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │ COMMIT  │        │ COMMIT  │        │ COMMIT  │
   └─────────┘        └─────────┘        └─────────┘
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │   ACK   │        │   ACK   │        │   ACK   │
   └─────────┘        └─────────┘        └─────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌─────────────┐
                    │  Transaction done│
                    └─────────────┘
```
**Exceptional case: A participant votes NO:**

```text
                    Coordinator
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   Participant A            Participant B            Participant C
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │   YES   │        │   NO    │        │   YES   │
   └─────────┘        └─────────┘        └─────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌─────────────┐
                    │ Decision: ABORT│
                    └─────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │  ABORT  │        │  ABORT  │        │  ABORT  │
   └─────────┘        └─────────┘        └─────────┘
```
**2PC state transition diagram:**

```text
Participant states:
INIT → PREPARED → COMMITTED
  │        │         ↑
  └────────┴─→ ABORTED

Coordinator states:
INIT → WAIT → COMMIT/ABORT → END
```

**2PC failure scenarios:**

```text
Scenario 1: Coordinator failure
Coordinator ──X──  (failed)
Participants remain PREPARED and cannot decide whether to commit or roll back
→ Blocking problem

Scenario 2: Network partition
Coordinator ────┐    ┌──── Participant A (received COMMIT)
          │    │
          X    X     Network partition
          │    │
Participant B ───┘    └──── Participant C (message not received)
→ Data inconsistency
```

**Bank transfer example:**
```text
Transaction: Transfer 100 yuan from account A to account B

Phase 1:
- Bank A: Check that account A balance ≥100 and lock 100 yuan → YES
- Bank B: Check that account B can receive the transfer → YES

Phase 2:
- Coordinator: Receive all YES votes and decide COMMIT
- Bank A: Deduct 100 yuan from account A
- Bank B: Credit 100 yuan to account B

If Bank A returns NO (insufficient balance):
- Coordinator: Decide ABORT
- Bank A: Release the lock
- Bank B: Cancel the prepared state
```

**Limitations of 2PC**:

| Problem | Description | Impact |
|------|------|------|
| **Blocking problem** | Participants cannot decide when the coordinator fails | Reduced system availability |
| **Single point of failure** | The coordinator is a system bottleneck | Poor fault tolerance |
| **Performance problem** | Requires two rounds of network communication | Higher latency |

#### 4.3.2 Distributed Locks

Distributed locks are an important mechanism for ensuring mutually exclusive access to resources in distributed systems. They address contention arising when multiple nodes access shared resources simultaneously.

##### 4.3.2.1 Problem Description and Requirements

**Core problem**: How to implement mutually exclusive access to shared resources in a distributed environment.

**Fundamental requirements of distributed locks**:

| Requirement | Meaning | Implementation Challenge |
|------|------|----------|
| **Mutual exclusion** | Only one client holds the lock at any given time | Guaranteeing consistency during network partitions |
| **Deadlock freedom** | The system does not enter a deadlocked state | Releasing locks when clients fail |
| **Fault tolerance** | The lock service itself is highly available | Handling failures of lock service nodes |
| **Fairness** | Locks are acquired in request order | Guaranteeing ordering in a distributed environment |

##### 4.3.2.2 Fundamental Idea of Distributed Locks

A distributed lock resembles a real-world queue ticketing system. Imagine conducting transactions at a bank:

Traditional single-machine lock = Queueing within a bank:
- There is only one service counter, and everyone queues in front of it.
- Once the preceding customer finishes, the next customer's turn naturally arrives.
- This is simple and straightforward, but can only be used within one bank branch.

Distributed lock = Unified queueing system across bank branches nationwide:
- Multiple bank branches share the same queue ticketing system.
- Regardless of the branch, customers must first obtain a ticket before conducting a transaction.
- This ensures that only one person can conduct a particular transaction at any given time.

##### 4.3.2.3 Principles of Distributed Lock Implementation

**Fundamental implementation steps**:

1. Acquire the lock (obtain a ticket):
   - Send a ticket acquisition request to shared storage (such as Redis).
   - If the ticket does not exist, create it and mark it as belonging to the requester.
   - If the ticket already exists, wait or return a failure.

2. Use the lock (conduct the transaction):
   - After obtaining the ticket, safely access the shared resource.
   - Other processes see that the ticket exists and know that someone is using the resource.

3. Release the lock (complete the transaction):
   - Verify that the ticket actually belongs to the requester (to prevent accidentally deleting another owner's ticket).
   - Delete the ticket so that other processes can acquire the lock.

4. Timeout mechanism (prevent indefinite occupation without processing):
   - Each ticket has a validity period and automatically expires.
   - This prevents a process crash from causing a lock to remain unreleased indefinitely.

**Summary of core mechanisms**:

| Step | Operation | Purpose |
|------|------|------|
| **Lock acquisition** | Create a lock record with a unique identifier in shared storage | Establish mutually exclusive access rights |
| **Lock validation** | Ensure that only the lock owner can operate on the resource | Prevent erroneous operations |
| **Automatic expiration** | Set a timeout mechanism to prevent deadlocks | Improve system fault tolerance |
| **Lock release** | Explicitly release the lock after completing the operation or wait for automatic expiration | Release the resource for use by other processes |

##### 4.3.2.4 Practical Application Scenarios

| Scenario | Problem | Distributed Lock Solution |
|------|------|------------------|
| **Inventory decrement** | Multiple users simultaneously purchase the last item | Lock the product ID to ensure atomic inventory decrement |
| **Order number generation** | Avoid generating duplicate order numbers | Lock the order number generator |
| **Scheduled tasks** | Prevent multiple servers from simultaneously executing the same scheduled task | Lock the task name; only the server that acquires the lock executes the task |
| **Cache updates** | Prevent multiple requests from simultaneously updating the cache during a cache stampede | Lock the cache key; only one request is responsible for updating it |

#### 4.3.3 Load Distribution Challenges

Appropriate load distribution is a fundamental challenge in distributed systems. As systems grow and their nodes change dynamically, traditional load distribution methods face problems such as high data migration costs and uneven workloads. These problems require more intelligent load distribution strategies.

##### 4.3.3.1 Problem Description and Algorithm Comparison

**Core problem**: How to distribute requests among multiple servers to optimize resource utilization and response times.

**Comparison of load balancing algorithms**:

| Algorithm | Principle | Advantages | Disadvantages | Suitable Scenarios |
|------|------|------|------|----------|
| **Round Robin** | Assign requests to each server in turn | Simple and fair | Does not account for differences in server performance | Servers with similar performance |
| **Weighted Round Robin** | Assign requests according to weights | Accounts for differences in server capacity | Static weights cannot be adjusted dynamically | Known and stable server performance |
| **Least Connections** | Assign requests to the server with the fewest connections | Dynamically balances workloads | Requires maintenance of connection state | Long-lived connections |
| **Consistent Hashing** | Assign requests based on hash values | Minimal impact when nodes change | Potential load imbalance | Caching, distributed storage |

##### 4.3.3.2 Fundamental Idea of Consistent Hashing

Consistent hashing resembles a real-world circular-table meal distribution system. Imagine the following scenario:

Traditional hashing = Restaurant with fixed seats:
- There are 10 seats numbered 0-9, and guests are assigned seats using the hash value of their name % 10.
- If 1 seat is added, increasing the total to 11, almost all guests must change seats.
- Large volumes of data migration affect system stability.

Consistent hashing = Circular-table restaurant:
- The circular table contains many positions (0 to 2^32-1).
- Waiters (servers) and guests (data) are both positioned around the circular table.
- Each guest sits beside the nearest waiter in the clockwise direction.
- When waiters are added or removed, only adjacent guests need to change positions.

##### 4.3.3.3 Operating Principles of Consistent Hashing

**Implementation steps**:

1. Construct the hash ring:
   - Visualize the hash space from 0 to 2^32-1 as a circular ring.
   - Map server nodes to positions on the ring using a hash function.

2. Locate data:
   - Map data keys onto the ring using the same hash function.
   - Search clockwise for the first server node, which is responsible for storing the data.

3. Virtual nodes:
   - Create multiple virtual nodes for each physical server (such as server1:0, server1:1, server1:2).
   - Distribute virtual nodes evenly around the ring to address load imbalance.

4. Node changes:
   - Adding a node: Only data between the new node and its preceding node is affected.
   - Removing a node: Only the data belonging to that node needs to be migrated to the next node.

**Summary of core mechanisms**:

| Step | Operation | Purpose |
|------|------|------|
| **Hash ring construction** | Map server nodes to fixed positions on the hash ring | Establish the foundation for data distribution |
| **Virtual nodes** | Create multiple virtual nodes for each physical server | Improve load balancing effectiveness |
| **Data location** | After hashing the data key, search clockwise for the first server node | Determine the data storage location |
| **Dynamic scaling** | When adding or removing nodes, only data migration involving adjacent nodes is affected | Minimize data migration costs |

##### 4.3.3.4 Comparison of the Advantages of Consistent Hashing

| Characteristic | Traditional Hashing | Consistent Hashing |
|------|----------|------------|
| **Data migration volume** | Almost all data needs to be migrated when nodes change | Only data associated with adjacent nodes needs to be migrated |
| **Load balancing** | Uniform distribution when the number of nodes is fixed | Uniform distribution through virtual nodes |
| **Scalability** | Scaling out has a substantial impact on the system | Scaling out has minimal impact |
| **Fault tolerance** | Node failures have a substantial impact | Node failures affect only adjacent data |

##### 4.3.3.5 Practical Application Scenarios

| Scenario | Application | Advantage |
|------|------|------|
| **Distributed caching** | Redis Cluster, Memcached | Minimal impact on cache hit rates when nodes are added |
| **Distributed storage** | Cassandra, DynamoDB | Low data sharding and migration costs |
| **Load balancing** | Consistent hashing load balancers | Session persistence when backend servers change |
| **CDN** | Content delivery networks | Minimal redistribution of content when cache nodes change |

#### 4.3.4 Failure Handling Challenges

Failure handling in distributed systems is a complex challenge involving multiple stages, including failure detection, failure isolation, and failure recovery. Given fundamental challenges such as network partitions and clock skew, accurately identifying failures, avoiding false detections, and rapidly restoring services are core problems that distributed system design must address.

##### 4.3.4.1 Problem Description and Mechanism Comparison

**Core problem**: How to detect node failures promptly in distributed systems and take appropriate action.

**Comparison of failure detection mechanisms**:

| Mechanism | Principle | Advantages | Disadvantages | Suitable Scenarios |
|------|------|------|------|----------|
| **Heartbeat detection** | Periodically send heartbeat messages | Simple, good real-time responsiveness | Network jitter may cause false detections | Cluster management |
| **Lease mechanism** | Time-based failure detection | Reduces network overhead | Stringent clock synchronization requirements | Distributed locks |
| **Gossip protocol** | Propagate state information between nodes | Decentralized, strong fault tolerance | Longer convergence time | Large-scale clusters |
| **Failure detector** | Based on timeouts and suspicion mechanisms | Comprehensive theoretical foundations | Complex implementation | Consensus algorithms |

##### 4.3.4.2 Fundamental Idea of Failure Detection

Failure detection resembles a real-world roll-call attendance system:

Traditional roll call = Centralized failure detection:
- The teacher periodically calls students' names, and students respond "present."
- If a student does not respond, the student is considered absent.
- This is simple and straightforward, but places a heavy burden on the teacher.

Distributed roll call = Distributed failure detection:
- Students monitor one another and periodically exchange greetings.
- If a student does not respond for an extended period, neighboring students report this to the teacher.
- This reduces the teacher's workload but requires a coordination mechanism to ensure that failed nodes are identified accurately.

##### 4.3.4.3 Operating Principles of Failure Detection

**Fundamental implementation steps**:

1. Heartbeat mechanism:
   - Each node periodically sends an "I am still alive" signal.
   - Other nodes record the time at which a heartbeat is received.
   - If no heartbeat arrives within a predefined interval, a failure is inferred.

2. Timeout determination:
   - Set a reasonable timeout threshold (such as 5 seconds).
   - Too short: Network delays may cause false detections.
   - Too long: Failure detection takes excessively long.

3. Failure notification:
   - After detecting a failure, notify the relevant components.
   - Trigger failure recovery mechanisms (such as a new election or data migration).

**Summary of core mechanisms**:

| Step | Operation | Purpose |
|------|------|------|
| **Heartbeat transmission** | Each node periodically sends a liveness signal to the monitoring center | Demonstrate that the node is operating normally |
| **Timeout detection** | The monitoring center checks whether the elapsed time since a node's heartbeat exceeds the predefined threshold | Identify potentially failed nodes |
| **Failure determination** | Nodes that time out are marked as failed | Confirm failures and initiate the recovery process |
| **Recovery detection** | Automatically restore the status of failed nodes when they resume sending heartbeats | Support automatic node recovery |

##### 4.3.4.4 Failure Detection Challenges and Solutions

| Challenge | Problem Description | Solution |
|------|----------|----------|
| **Network partitions** | Network disconnections cause false detection of node failures | Use multipath detection and quorum mechanisms |
| **Clock skew** | Clocks on different nodes are not synchronized | Use relative time intervals rather than absolute time |
| **Load impact** | Heartbeats are delayed under heavy workloads | Dynamically adjust timeout thresholds |
| **Split-brain problem** | Network partitions result in multiple "active" clusters | Use an odd number of nodes and quorum voting |

**Practical application scenarios**:

| Scenario | Failure Detection Method | Characteristics |
|------|-------------|------|
| **Database clusters** | Primary-replica heartbeat detection | Automatically fail over to a replica when the primary node fails |
| **Microservices architecture** | Health checks by a service registry | Unhealthy services are automatically removed from load balancing |
| **Distributed storage** | Mutual monitoring between nodes | Data on failed nodes is automatically migrated to other nodes |
| **Container orchestration** | Kubernetes health probes | Failed containers are automatically restarted or rescheduled |

---

## 5. Core Theories of Distributed Systems

**Chapter introduction**:

Having examined the core challenges facing distributed systems, we now need to study the fundamental theories that guide distributed system design. These theories not only help us understand the intrinsic constraints of distributed systems but also provide a theoretical basis for making appropriate trade-offs in practical design.

**Learning objectives**:

- Develop an in-depth understanding of the implications and practical significance of the CAP theorem.
- Master BASE theory as an alternative to ACID.
- Understand various consistency models and their applicable scenarios.
- Establish a theoretical foundation for distributed system design.

**Content overview**:

- 4.1 CAP theorem: Trade-offs among consistency, availability, and partition tolerance.
- 4.2 BASE theory: Basically available, soft state, and eventual consistency.
- 4.3 Consistency models: The hierarchy from strong consistency to eventual consistency.

**Relationships among the theories**:

- The CAP theorem reveals the fundamental constraints of distributed systems.
- BASE theory provides practical design approaches under CAP constraints.
- Consistency models distinguish different levels of consistency and their implementation methods.

### 5.1 CAP Theorem

The **CAP theorem** (also known as **Brewer's theorem**) is a foundational theory of distributed system design. It was proposed by Professor **Eric Brewer** of the University of California, Berkeley, in 2000 [3], and subsequently given a rigorous mathematical proof by Seth Gilbert and Nancy Lynch in 2002.

The theorem states that a distributed system can simultaneously satisfy at most two of the following three properties:

- **C (Consistency)**: Consistency
- **A (Availability)**: Availability  
- **P (Partition Tolerance)**: Partition tolerance

#### 5.1.1 Theorem Overview and Everyday Interpretation

Imagine a chain banking system with branches throughout the country. The CAP theorem tells us that the design of this banking system faces a fundamental trade-off.

**Everyday analogy**:

- **Consistency**: This is like requiring account balance information across all branches to be fully synchronized. After any transaction, the balance retrieved at every branch nationwide must be identical.
- **Availability**: This is like requiring the bank to operate 24 hours a day, 7 days a week, so that customers can conduct transactions normally at any time.
- **Partition tolerance**: This is like requiring branches in different locations to continue serving customers independently even if communication links between certain cities are interrupted.

**Fundamental conflict**: When a network failure occurs (for example, communication between Beijing and Shanghai is interrupted), the banking system must choose one of the following two strategies:

1. **Guarantee consistency at the expense of availability**: Suspend all services until the network is restored, ensuring that the data remains fully consistent.
2. **Guarantee availability at the expense of consistency**: Continue providing services, but accept the possibility of data inconsistency.

##### 5.1.1.1 CAP Triangle Illustration

```text
                    C (Consistency)
                   /               \
                  /   Ideal state   \
                 /    (impossible)   \
                /                     \
               /                       \
              /                         \
             /                           \
            /                             \
           /                               \
          /                                 \
         /                                   \
        /                                     \
       /                                       \
      /                                         \
     /                                           \
    /                                             \
   /                                               \
  /                                                 \
 /                                                   \
P (Partition Tolerance) ——————————————————————— A (Availability)
```

**Practical choices:**
- **CP systems**: Core banking systems (consistency + partition tolerance)
- **AP systems**: Social media (availability + partition tolerance)  
- **CA systems**: Single-machine databases (consistency + availability, no partitions)

##### 5.1.1.2 Network Partition Scenario Illustration

```text
[Normal conditions — ideal CAP]
Node A ←———————→ Node B ←————————→ Node C
 ↑                                    ↑
 └————————— Data synchronization ——————┘
Status: C✅ A✅ P✅ (no partition occurs)

[Network partition occurs — a choice must be made]
Node A ←——————→ Node B     ❌     Node C
 ↑                ↑                  ↑
 └— Synchronization ┘       Independent operation
```

**Choice 1 — CP strategy (sacrificing availability):**
- Node A: Suspend service ❌
- Node B: Suspend service ❌  
- Node C: Suspend service ❌
- Result: Data is consistent ✅, but service is unavailable ❌

**Choice 2 — AP strategy (sacrificing consistency):**
- Node A: Continue providing service ✅
- Node B: Continue providing service ✅
- Node C: Continue providing service ✅
- Result: Service is available ✅, but data may be inconsistent ❌

#### 5.1.2 Detailed Analysis of the Three CAP Properties

##### 5.1.2.1 Consistency — Uniformity of Data

**Conceptual understanding**: Consistency requires all nodes in a distributed system to have the same view of the same data at a given time. This resembles a nationwide supermarket chain: regardless of the city or branch you visit, the price and inventory information retrieved for the same product should be identical.

**Mathematical definition**:
For any data item $x$ in a distributed system, at any time $t$, the values read by all nodes $n_i$ must be identical:

$$\forall t, \forall n_i, n_j \in N: \mathrm{read}(x, n_i, t) = \mathrm{read}(x, n_j, t)$$

**Practical challenge**: To achieve strong consistency, the system must wait for acknowledgment from all nodes whenever data is updated. This increases latency and may affect system performance.

##### 5.1.2.2 Availability — Continuous Access to Services

**Conceptual understanding**: Availability requires the system to continue providing services even when some components fail. This resembles a hospital emergency department, which must provide uninterrupted medical services to patients 24 hours a day and cannot stop admitting patients simply because a physician is on leave.

**Mathematical definition**:
The system can respond to client requests at any time. Availability is defined as:

$$Availability = \frac{\text{Number of successfully answered requests}}{\text{Total number of requests}} \geq \theta$$

where $\theta \in (0,1]$ is the acceptable availability threshold.

**Practical challenge**: High availability generally requires redundant design and rapid failover mechanisms, but these may conflict with strong consistency requirements.

##### 5.1.2.3 Partition Tolerance — Resilience to Network Failures

**Conceptual understanding**: Partition tolerance requires a system to continue operating when a network partition occurs (that is, when some nodes cannot communicate with one another). This resembles a situation in which telephone lines between certain cities are interrupted, but bank branches in each location should still be able to handle transactions for local customers independently.

**Mathematical definition**:
When a network partition occurs, the system must continue operating. Let $P$ denote a partition event. The system must satisfy:

$$P \text{ occurs} \Rightarrow \text{System continues to operate}$$

**Practical challenge**: Network partitions are unavoidable in real-world distributed environments. Consequently, partition tolerance is generally an essential property.

#### 5.1.3 Comparative Summary of the Three CAP Properties

| **Property** | **Intuitive Interpretation** | **Technical Requirement** | **Banking System Scenario** |
|------|------|----------|----------|
| **Consistency** | The same data is visible everywhere | After a data update, reads from any location return the latest value | After a deposit at an ATM in Beijing, an ATM in Shanghai immediately displays the correct balance |
| **Availability** | The system can be used normally at any time | User requests receive responses at any time | Customers can still check balances and transfer funds even when some servers fail |
| **Partition Tolerance** | The system continues operating when network connections are interrupted | When nodes cannot communicate, each node provides services independently | When the dedicated Beijing–Shanghai communication link is interrupted, banks in both cities can continue processing transactions independently |

#### 5.1.4 CAP Combination Strategies and Practical Applications

**Why can only two of the three properties be selected?**

In the real world, network partitions are unavoidable. Just as transportation between cities may be disrupted by weather, accidents, or other causes, communication between distributed system nodes may be interrupted by network failures. Therefore, **partition tolerance (P) is generally mandatory**, which means that in practice we choose between **consistency (C) and availability (A)**.

| **Combination Type** | **Guaranteed Properties** | **Sacrificed Property** | **Core Idea** | **Suitable Scenarios** | **Representative Systems** | **Current Version** |
|------------|------------|------------|------------|------------|------------|------------|
| **CA systems** | Consistency + availability | Partition tolerance | Both guarantees in a stable network environment | Single data center, local area network environments | Traditional relational databases (single-machine) | MySQL 8.0.x |
| **CP systems** | Consistency + partition tolerance | Availability | "It is preferable to deny service than to return incorrect data" | Finance, inventory, and other scenarios requiring strong consistency | HBase 2.5.x, MongoDB 7.0.x | - |
| **AP systems** | Availability + partition tolerance | Strong consistency | "Service takes priority; data will eventually become consistent" | Content delivery, social networks | DNS, Cassandra 5.0.x, DynamoDB | - |

**Selection principles**:
- **CA systems**: Suitable for environments with an extremely low risk of network partitions; if a partition occurs, the system can no longer operate.
- **CP systems**: Suspend service when a network partition occurs until recovery, ensuring absolutely reliable data but potentially becoming temporarily unavailable.
- **AP systems**: Continue providing service even when a network partition occurs, prioritizing the user experience but potentially displaying stale data.

### 5.2 BASE Theory

BASE theory (Basically Available, Soft State, Eventually Consistent) extends the CAP theorem and provides practical guidance for designing highly available distributed systems.

**Core idea**: If the CAP theorem tells us that "we cannot have everything simultaneously," BASE theory tells us "how to achieve the best possible outcome under real-world constraints."

BASE theory comprises three core concepts:
- **BA (Basically Available)**: Basic availability — the system can still provide degraded services when failures occur.
- **S (Soft State)**: Soft state — the system is permitted to remain in intermediate states for a period of time.
- **E (Eventually Consistent)**: Eventual consistency — the system ultimately reaches a consistent state.

#### 5.2.1 Theory Overview and Everyday Interpretation

**Everyday analogy**: BASE theory resembles a modern logistics system. When you shop online:
- **Basically available**: Even if one warehouse encounters a problem, the system can still dispatch goods from other warehouses, preserving the basic shopping experience.
- **Soft state**: The order status may display different information at different times (order placed → payment completed → order dispatched). These intermediate states are normal.
- **Eventually consistent**: Ultimately, the data across all systems (inventory, finance, and logistics) becomes consistent, and products are neither deducted from inventory more than once nor lost.

##### 5.2.1.1 Illustration of the Relationship Between BASE and CAP

**Constraints of the CAP theorem:**

```text
                 C (Strong Consistency)
                /                      \
               /                        \
              /   Ideal but impossible   \
             /                            \
            /                              \
           P —————————————————————————————— A
(Partition Tolerance)                (High Availability)
```

**Practical choice: CP or AP:**

**The solution offered by BASE theory:**

```text
                 C (Strong Consistency)
                /                      \
               /                        \
              /                          \
             /        BASE region         \
            /    ┌────────────────────┐    \
           /     │ Basically avail. BA│     \
          /      │ Soft state S       │      \
         P ——————│ Eventual consist. E│—————— A
                 └────────────────────┘
```
**BASE strategy**: Build on AP to achieve weak consistency over time.

- t0: Data update → Inconsistent state begins
- t1: Some nodes synchronize → Soft state period  
- t2: More nodes synchronize → Gradual convergence
- t3: All nodes synchronize → Eventual consistency

**Strong consistency**: Requires consistency at time t0 (CP)
**Eventual consistency**: Allows inconsistency during t0-t3 (BASE)

#### 5.2.2 Mathematical Formalization of BASE Theory

**Definition 5 (Basically Available)**:
The system can still provide degraded services under failure conditions. Basic availability is defined as:
$$BA = \frac{\text{Number of successful degraded-service responses}}{\text{Total number of requests}} \geq \alpha$$
where $\alpha$ is the basic availability threshold, typically $\alpha < \theta$ (the full availability threshold).

***Intuitive explanation***: Consider an elevator that is partially malfunctioning. Although it may operate more slowly or reach only certain floors, it remains usable rather than ceasing service completely.

**Definition 6 (Soft State)**:
System states may remain inconsistent within a time window $\Delta t$:
$$\exists \Delta t > 0: \mathrm{state}(n_i, t) \neq \mathrm{state}(n_j, t), \forall t \in [t_0, t_0 + \Delta t]$$

***Intuitive explanation***: Consider the number of likes on WeChat Moments. Different counts may be visible at different times. This is normal because the data is still being synchronized.

**Definition 7 (Eventually Consistent)**:
There exists a finite time $T$ such that the system ultimately reaches a consistent state:
$$\exists T < \infty: \forall t > T, \forall n_i, n_j \in N: \mathrm{state}(n_i, t) = \mathrm{state}(n_j, t)$$

***Intuitive explanation***: Consider a bank transfer. Although the funds may not arrive immediately, the records of all banks ultimately become consistent, and money does not disappear or appear out of nowhere.

**Convergence theorem**: In the absence of new updates, the system state converges to a consistent state:
$$\lim_{t \to \infty} \max_{i,j} |\mathrm{state}(n_i, t) - \mathrm{state}(n_j, t)| = 0$$

***Intuitive explanation***: Consider ripples on the surface of water. If no more stones are thrown into the water, the ripples ultimately subside completely, and the water surface reaches the same height everywhere.

#### 5.2.3 Detailed Explanation of BASE Theory

##### 5.2.3.1 Basically Available

**Conceptual understanding**: Basic availability means that when a system encounters failures, it can maintain the normal operation of its core functions through measures such as service degradation or rate limiting, rather than suspending service entirely.

**Everyday analogy**: During a sudden epidemic, a hospital may be unable to provide all routine services, but its emergency department and intensive care unit continue operating normally, ensuring the provision of the most critical medical services.

##### 5.2.3.2 Soft State

**Conceptual understanding**: Soft state permits the system to remain in intermediate states for a period of time without requiring real-time strong consistency. Data differences may exist between nodes, and these differences are resolved during subsequent synchronization.

**Everyday analogy**: Consider the "processing" status of a bank transfer. The money has already been deducted from your account but has not yet reached the recipient's account. This intermediate state is normal and necessary.

##### 5.2.3.3 Eventually Consistent

**Conceptual understanding**: Eventual consistency guarantees that, in the absence of new update operations, the system ultimately reaches a consistent state. This consistency is not immediate, but it is guaranteed.

**Everyday analogy**: Consider the dissemination of news. An important news story may first circulate in one region and then gradually spread throughout the country, until everyone ultimately knows its content.

##### 5.2.3.4 Comparative Summary of Properties

| Property | Meaning | Implementation Methods | Application Example | Advantages | Challenges |
|------|------|----------|----------|------|------|
| **Basically available** | The system continues to provide basic services when failures occur | Service degradation, rate limiting, circuit breaking | An e-commerce system provides only browsing functionality during a failure | Improves system resilience | Requires the design of service degradation strategies |
| **Soft state** | System states may remain inconsistent for a period of time | Asynchronous processing, message queues | Asynchronous updates to order status | Improves system performance | Increases complexity |
| **Eventually consistent** | The system ultimately reaches a consistent state | Compensation mechanisms, periodic synchronization | Eventual synchronization of a distributed cache | Balances performance and consistency | Requires conflict resolution |

### 5.3 Consistency Models

Distributed systems have various levels and models of consistency, each with its own application scenarios and implementation complexity.

#### 5.3.1 Illustration of the Consistency Model Hierarchy

**Hierarchy of consistency strength:**

```text
Strong consistency ←————————————————————————————————————→ Weak consistency
(High latency, low availability)              (Low latency, high availability)
```

**Consistency model spectrum:**

| Consistency Model | Linearizability<br/>(Linearizable) | Sequential Consistency<br/>(Sequential) | Causal Consistency<br/>(Causal) | Session Consistency<br/>(Session) | Eventual Consistency<br/>(Eventual) |
|-----------|------------------------------|----------------------------|------------------------|-------------------------|---------------------------|
| **Strength of guarantee** | Strongest guarantee | Global ordering | Causal relationships | Single session | Weakest guarantee |
| **Characteristics** | Real-time requirements | No real-time requirement | Local ordering | Individual perspective | Eventual convergence |

**Implementation complexity versus performance:**

```text
High complexity ↑                                      ↑ Low performance
                │                                      │
                │ Linearizability ●                    │
                │                 │                    │
                │ Sequential consistency ●             │
                │                        │             │
                │ Causal consistency       ●           │
                │                          │           │
                │ Session consistency        ●         │
                │                            │         │
                │ Eventual consistency          ●       │
                │                                      │
 Low complexity └──────────────────────────────────────→ High performance
```
**Mapping to application scenarios:**

| Consistency Model | Linearizability | Sequential Consistency | Causal Consistency | Eventual Consistency |
|-----------|-----------|-----------|-----------|-----------|
| **Typical applications** | • Bank transfers<br/>• Inventory decrements<br/>• Competitive ticket booking systems<br/>• Flash sales | • Stock trading<br/>• Game leaderboards<br/>• Collaborative editing<br/>• Distributed locks | • Social media<br/>• Comment replies<br/>• Messaging systems<br/>• News notifications | • DNS systems<br/>• CDN caches<br/>• User profiling<br/>• Recommendation systems |

#### 5.3.2 Mathematical Definitions of Consistency Models

**Definition 8 (Linearizability)**:
For any sequence of operations, there exists a global temporal ordering such that:
$$\forall op_i, op_j: \mathrm{real_time}(op_i) < \mathrm{real_time}(op_j) \Rightarrow \mathrm{order}(op_i) < \mathrm{order}(op_j)$$

**Intuitive explanation**: Linearizability is like arranging all operations along a single timeline in real-time order. If operation A completes before operation B in the real world, the effects observed by all nodes in the system must also place A before B. This is the strongest consistency guarantee, as though all nodes shared a single global clock.

**Definition 9 (Sequential Consistency)**:
All nodes observe the same order of operations, but that order need not agree with actual time:
$$\exists \text{ global order } \sigma: \forall n_i \in N, \mathrm{view}(n_i) = \sigma$$

**Intuitive explanation**: Sequential consistency is like everyone watching the same film. Although it may not be a live broadcast, everyone sees the events of the story in the same order. The system may rearrange operations, but all nodes must observe the same storyline.

**Definition 10 (Causal Consistency)**:
If operation $a$ causally precedes operation $b$ (denoted by $a \rightarrow b$), all nodes observe $a$ before $b$:
$$a \rightarrow b \Rightarrow \forall n_i \in N: \text{order}_i(a) < \text{order}_i(b)$$

**Intuitive explanation**: Causal consistency follows the logic of cause and effect. If event A causes event B (for example, sending a message before receiving its reply), all nodes must observe A before B. However, if two events have no causal relationship (for example, two people posting on WeChat Moments simultaneously), different nodes may observe them in different orders.

**Definition 11 (Session Consistency)**:
Consistency is guaranteed within an individual session $s$:
$$\forall op_i, op_j \in \mathrm{session}(s): \mathrm{order}_s(op_i) = \mathrm{order}_s(op_j)$$

**Intuitive explanation**: Session consistency resembles a personalized service. During your session (for example, from logging into a shopping website until logging out), the data changes you observe are ordered and coherent. Different users, however, may observe different data states, as though everyone had an individual perspective.

#### 5.3.3 Classification of Consistency Models

| Consistency Model | Strength | Characteristics | Implementation Complexity | Performance Impact | Application Scenarios |
|------------|------|------|------------|----------|----------|
| **Strong consistency** | Strongest | All nodes observe the same data simultaneously | High | Large | Financial transactions, inventory management |
| **Sequential consistency** | Strong | All nodes observe the same order of operations | High | Large | Distributed databases |
| **Causal consistency** | Moderate | Guarantees the ordering of causally related operations | Moderate | Moderate | Social networks, collaborative systems |
| **Session consistency** | Moderate | Guarantees consistency within an individual session | Moderate | Small | Web applications, shopping carts |
| **Eventual consistency** | Weak | Data eventually becomes consistent across all nodes | Low | Small | DNS, CDN, caching systems |
| **Weak consistency** | Weakest | Does not guarantee when consistency will be achieved | Low | Small | Real-time games, live video streaming |

#### 5.3.4 Causal Consistency and Vector Clocks

##### 5.3.4.1 Detailed Explanation of Causal Consistency

**Definition**: If operation A logically occurs before operation B, all nodes should observe the effects of A before the effects of B.

**Core characteristics**:
- **Preservation of causal relationships**: Causally related operations must be executed in order.
- **Freedom of concurrent operations**: Operations without causal relationships may be executed in any order.
- **Local consistency**: Only local causal ordering needs to be guaranteed; global ordering is not required.

##### 5.3.4.2 Mathematical Definition of Vector Clocks

**Definition 12 (Vector Clock)**[8]:
For a system with $n$ nodes, the vector clock of node $i$ is defined as:
$$VC_i = [c_1, c_2, \ldots, c_n]$$
where $c_j$ represents the logical time known to node $i$ for node $j$.

**Intuitive understanding**: A vector clock is like a notebook maintained by each node, recording the event counters of itself and all other nodes. For example, in a system with 3 nodes, node A's vector clock `[3, 1, 2]` indicates that:

- Node A itself has experienced 3 events.
- Node A knows that node B has experienced 1 event.  
- Node A knows that node C has experienced 2 events.

**Vector clock update rules**:

1. **Local event**: $VC_i[i] = VC_i[i] + 1$
   - **Intuitive explanation**: When a node performs an action (such as computation or storage), it increments its own counter by 1.

2. **Message transmission**: Attach $VC_i$ to the message.
   - **Intuitive explanation**: When sending a message, make a copy of the node's notebook and attach it to the message.

3. **Message reception**: $VC_i[j] = \max(VC_i[j], VC_{msg}[j]), \forall j$, then $VC_i[i] = VC_i[i] + 1$
   - **Intuitive explanation**: After receiving a message, compare the notebook attached to the message with the node's own notebook. Take the larger number for each node (representing more recent information), and finally increment the node's own counter by 1.

**Determining causal relationships**:

- $VC_a < VC_b \iff \forall i: VC_a[i] \leq VC_b[i] \land \exists j: VC_a[j] < VC_b[j]$ ($a$ causally precedes $b$)
  - **Intuitive explanation**: If every entry in event a's notebook is no greater than the corresponding entry in event b's notebook, and at least one entry is strictly smaller, then a occurs before b.
  
- $VC_a \parallel VC_b \iff VC_a \not< VC_b \land VC_b \not< VC_a$ ($a$ and $b$ are concurrent)
  - **Intuitive explanation**: If the notebooks of two events cannot be ordered (some entries are larger for a and others are larger for b), the events occur concurrently, with no precedence relationship.

##### 5.3.4.3 Operating Mechanism of Vector Clocks

**Core idea**: A vector clock is like a notebook maintained by each node, recording the event counts of itself and other nodes.

**Workflow**:

1. **Initialization**: Each node maintains a vector of length N (where N is the total number of nodes).
2. **Local event**: $VC_i[i] = VC_i[i] + 1$
3. **Message transmission**: Attach the current vector clock to the message.
4. **Message reception**: $VC_i[j] = \max(VC_i[j], VC_{msg}[j]), \forall j$, then $VC_i[i] = VC_i[i] + 1$
5. **Causality determination**: Determine causal relationships between events by comparing vector clocks.

##### 5.3.4.4 Applications and Comparison of Vector Clocks

**Principal application scenarios**:

| Application Domain | Representative Systems | Purpose |
|----------|----------|------|
| **Distributed databases** | CouchDB, Riak | Detect data conflicts and achieve eventual consistency |
| **Version control systems** | Git, SVN | Determine commit ordering and merge strategies |
| **Distributed debugging** | System monitoring tools | Reconstruct causal chains of distributed events |

**Comparison of clock mechanisms**:

| Clock Type | Space Complexity | Causality Detection | Concurrency Detection | Application Scenarios |
|----------|------------|----------|----------|----------|
| **Physical clock** | O(1) | ❌ | ❌ | Single-machine systems |
| **Logical clock** | O(1) | Partial | ❌ | Simple distributed systems |
| **Vector clock** | O(N) | ✅ | ✅ | Complex distributed systems |

---

## 6. Core Mechanisms of Distributed Systems

### 6.1 Consensus Algorithms

Consensus algorithms are among the most important mechanisms in distributed systems. They are used to reach agreement on a particular value among multiple nodes.

#### 6.1.1 Overview of the Consensus Problem

**Problem definition**:

In a distributed system with $n$ nodes, each node $i$ has an initial value $v_i$. A consensus algorithm must satisfy:

1. **Termination**: All correct nodes eventually decide on a value.
2. **Agreement**: All correct nodes decide on the same value.  
3. **Validity**: The decided value must be the initial value of some node.

**Classification of algorithms**:

| Algorithm Type | Fault Model | Representative Algorithms | Application Scenarios |
|----------|----------|----------|----------|
| **Crash fault tolerance** | Nodes stop operating but do not send erroneous information | Raft, Paxos | Most distributed systems |
| **Byzantine fault tolerance** | Nodes may send arbitrary erroneous information | PBFT, Tendermint | Blockchain, financial systems |

#### 6.1.2 Raft Algorithm

**Algorithm overview**:

**Raft** is an understandable crash fault-tolerant consensus algorithm proposed by Diego Ongaro and John Ousterhout in 2014[5]. Its central idea is to simplify the consensus process through a "strong leader" model: first elect a unique leader, and then assign responsibility for log replication to that leader.

**Three subproblems of the Raft algorithm**:

| Subproblem | Objective | Solution |
|--------|------|----------|
| **Leader election** | Elect a leader node | Randomized timeouts, voting mechanism |
| **Log replication** | The leader replicates the log to all nodes | Heartbeat mechanism, majority acknowledgment |
| **Safety** | Guarantee the safety properties of the system | Term mechanism, log matching |

**Core mechanisms**:

| Component | Function | Implementation Method |
|------|------|----------|
| **Node state** | Manage transitions between node roles | Follower → Candidate → Leader |
| **Leader election** | Elect a unique decision-maker | Randomized timeouts + majority voting |
| **Log replication** | Ensure data consistency | Leader-driven replication + majority acknowledgment |
| **Safety** | Prevent data conflicts | Term mechanism + log matching |

**Workflow**:

1. **Election phase**: A node initiates an election after a timeout, and the node that receives a majority of votes becomes the leader.
2. **Replication phase**: The leader receives client requests and commits them after replication to a majority of nodes.
3. **Failure recovery**: When the leader fails, a new leader is elected.

**Key characteristics of the Raft algorithm**:

| Characteristic | Description | Advantage |
|------|------|------|
| **Strong leader** | All log entries flow from the leader to followers | Simplifies the logic of log replication |
| **Leader election** | Uses randomized timeout intervals to avoid election conflicts | Enables rapid election of a new leader |
| **Membership changes** | Supports dynamic addition and removal of cluster members | Improves system maintainability |
| **Log matching** | Ensures that log entries at the same index on different nodes are identical | Ensures strong consistency |

**Raft versus other consistency algorithms**:

| Algorithm | Complexity | Difficulty of Understanding | Performance | Fault Tolerance | Application Scenarios |
|------|--------|----------|------|----------|----------|
| **Raft** | Moderate | Low | High | Crash faults | Most distributed systems |
| **Paxos**[6] | High | High | High | Crash faults | Systems with extremely stringent correctness requirements |
| **PBFT** | Very high | Very high | Moderate | Byzantine faults | Blockchain, financial systems |
| **Gossip** | Low | Low | Moderate | Network partitions | Eventually consistent systems |

**Practical applications of the Raft algorithm**:

| System | Application Scenario | Purpose |
|------|----------|------|
| **etcd** | Kubernetes configuration storage | Guarantees strong consistency of configuration data |
| **Consul** | Service discovery and configuration management | Maintains consistency of service registration information |
| **TiKV** | Distributed database storage engine | Guarantees consistency among data replicas |
| **LogCabin** | Distributed logging system | Ensures the ordering and consistency of log entries |

#### 6.1.3 Mathematical Properties of the Raft Algorithm

**Safety guarantees**:

1. **Election safety**: There is at most one leader in a given term.
   $$\forall \text{term}, \forall i, j: \mathrm{leader}(i, \text{term}) \land \mathrm{leader}(j, \text{term}) \Rightarrow i = j$$

2. **Log matching**: Log entries with the same index and term have identical contents.
   $$\log_i[k].term = \log_j[k].term \Rightarrow \log_i[k] = \log_j[k]$$

3. **Leader completeness**: Committed log entries remain unchanged in subsequent terms.
   $$\mathrm{committed}(entry, term_1) \Rightarrow \forall term_2 > term_1: entry \in \mathrm{leader_log}(term_2)$$

#### 6.1.4 Byzantine Fault-Tolerant Algorithms

**Problem background**:

In environments containing malicious nodes (which may send arbitrary erroneous information), Byzantine fault-tolerant algorithms are required.

**PBFT algorithm**[7]:

| Characteristic | Description | Requirement |
|------|------|------|
| **Fault tolerance** | Can tolerate $f$ Byzantine faults | Requires $3f + 1$ nodes |
| **Protocol phases** | Three phases: pre-prepare, prepare, commit | Each phase requires $2f + 1$ acknowledgments |
| **View change** | Handles primary node failures | Timeout mechanism + election of a new primary node |
| **Message complexity** | $O(n^2)$ | Suitable for small-scale networks |

**Comparison with Raft**:

| Dimension | Raft | PBFT |
|------|------|------|
| **Fault model** | Crash faults | Byzantine faults |
| **Node requirement** | $2f + 1$ | $3f + 1$ |
| **Message complexity** | $O(n)$ | $O(n^2)$ |
| **Application scenarios** | Internal systems | Open networks, blockchain |

### 6.2 Data Sharding and Replication

Consensus algorithms alone are insufficient to construct a complete distributed system. When dealing with massive volumes of data, two fundamental problems must be addressed:

1. **Data sharding**: How can large-scale data be distributed appropriately across multiple nodes?
2. **Data replication**: How can data reliability and availability be ensured?

These two problems are closely related to consensus algorithms:
- **Sharding strategies** affect the execution efficiency of consensus algorithms (such as log replication in Raft).
- **Replication mechanisms** require consensus algorithms to ensure consistency among replicas.
- **Failure recovery** relies on consensus algorithms for re-election and data synchronization.

This section examines the core technologies of data sharding and replication in depth, establishing a foundation for constructing highly available, high-performance distributed systems.

#### 6.2.1 Data Sharding Strategies

| Sharding Strategy | Principle | Advantages | Disadvantages | Application Scenarios |
|----------|------|------|------|----------|
| **Range sharding** | Partition data by range | Efficient range queries | Potential load imbalance | Time-series data, ordered data |
| **Hash sharding** | Partition data by hash value | Good load balancing | Difficult range queries | Random access, key-value storage |
| **Directory-based sharding** | Maintain a shard mapping table | High flexibility | The mapping table becomes a bottleneck | Complex sharding logic |
| **Consistent hashing** | Circular hash space | Minimal impact when nodes change | Complex implementation | Distributed caching |

**Principles of consistent hashing-based sharding**:

Consistent hashing-based sharding resembles arranging athletes and spectator seats around a circular running track. Imagine a circular stadium:

- **Hash ring**: A circular space ranging from 0 to $2^{32}-1$.
- **Storage nodes**: Distributed at different positions on the ring.
- **Data mapping**: Locate the nearest node clockwise on the ring according to the hash value.

**Core algorithm**:

```algorithm
Algorithm: Consistent Hashing-Based Sharding
Input: Data key key, node list nodes
Output: Node responsible for storing the data

1. Initialize the hash ring
   FOR each node IN nodes:
       FOR i = 1 TO number_of_virtual_nodes:
           virtual_node_key = node + ":" + i
           hash_value = hash(virtual_node_key)
           ring[hash_value] = node

2. Data sharding
   data_hash_value = hash(key)
   Search clockwise for the first node position
   RETURN the corresponding physical node
```

**Role of virtual nodes**:

| Characteristic | Without Virtual Nodes | With Virtual Nodes |
|------|------------|------------|
| **Load balancing** | Potentially uneven | More uniform |
| **Impact of node changes** | Potentially substantial | Impact is distributed |
| **Implementation complexity** | Simple | Slightly more complex |
| **Recommended number of virtual nodes** | - | 100-200 |

**Practical application scenarios**:

| Application | Reason for Use | Typical Scenarios |
|------|----------|----------|
| **Distributed caching** | Minimal impact when nodes change | Redis Cluster, Memcached |
| **Distributed storage** | Low data migration costs | Cassandra, DynamoDB |
| **Load balancing** | Smooth transitions when servers change | Consistent hashing load balancers |
| **CDN systems** | Uniform cache distribution | Content delivery networks |

#### 6.2.2 Data Replication Strategies

**Overview of replication strategies**:

| Replication Strategy | Principle | Consistency | Availability | Performance | Application Scenarios |
|----------|------|--------|--------|------|----------|
| **Primary-replica replication** | One primary node and multiple replica nodes | Strong consistency | Moderate | Good read performance | Read-heavy workloads |
| **Multi-primary replication** | Multiple primary nodes replicate data to one another | Eventual consistency | High | Good write performance | Write-intensive workloads |
| **Chain replication** | Nodes form a replication chain | Strong consistency | Moderate | Moderate | Sequential processing |
| **Quorum replication** | Majority-based replication | Tunable | High | Moderate | Balancing consistency and availability |

**Detailed explanation of primary-replica replication**:

Primary-replica replication uses a single write point. All write operations are executed on the primary node and then replicated asynchronously or synchronously to the replica nodes.

**Mathematical model**:
- Availability: $A = 1 - (1-p)^{n+1}$, where $p$ is the availability of an individual node and $n$ is the number of replica nodes.
- Read throughput: $T_{read} = T_{master} + n \times T_{slave}$
- Write throughput: $T_{write} = T_{master}$ (limited by the primary node)

**Practical application examples**:

| System | Replication Method | Characteristics | Application Scenarios | Current Version |
|------|----------|------|----------|----------|
| **MySQL** | Asynchronous/semi-synchronous replication | Read-write separation, low latency | Web application backends | 8.0.x |
| **Redis** | Asynchronous replication + Sentinel | In-memory caching, failover | Caching layer | 7.2.x |
| **PostgreSQL** | Streaming replication | Strong consistency options | Enterprise applications | 16.x |

**Detailed explanation of quorum replication**:

Quorum replication is based on the majority principle and requires acknowledgment from more than half of the nodes to complete an operation.

**Core parameters**:
- $N$: Total number of replicas.
- $W$: Number of acknowledgments required for a write operation.
- $R$: Number of acknowledgments required for a read operation.
- Strong consistency condition: $W + R > N$

**Consistency level configuration**:

| Configuration | W | R | Consistency | Availability | Application Scenarios |
|------|---|---|--------|--------|----------|
| **Strong consistency** | N | 1 | Strong | Low | Financial transactions |
| **Eventual consistency** | 1 | 1 | Weak | High | Social media |
| **Balanced configuration** | (N+1)/2 | (N+1)/2 | Moderate | Moderate | General business workloads |

**Practical system examples**:

| System | Default Configuration | Characteristics | Tuning Recommendations |
|------|----------|------|----------|
| **Cassandra** | W=1, R=1 | Prioritizes high availability | Adjust W and R according to business requirements |
| **DynamoDB** | Eventually consistent reads | AWS-managed | Use strongly consistent reads for critical data |
| **Riak** | N=3, W=2, R=2 | Balanced design | Adjust according to CAP requirements |

### 6.3 Heartbeat Mechanisms and Failure Detection

#### 6.3.1 Heartbeat Mechanism Design

**Principles of heartbeat mechanisms**:

A heartbeat mechanism enables nodes in a distributed system to periodically exchange liveness signals to detect node status and maintain cluster health.

**Core concepts**:
- **Heartbeat signal**: A message periodically sent by a node to demonstrate its liveness.
- **Heartbeat interval**: The time interval between heartbeat transmissions.
- **Timeout threshold**: The time limit used to determine whether a node has failed.
- **State maintenance**: Updating node states based on heartbeat information.

**Core heartbeat monitoring workflow**:

1. **Initialization**: Set the heartbeat interval and timeout threshold parameters.
2. **Heartbeat transmission**: Each node periodically sends liveness signals to other nodes.
3. **Monitoring and detection**: A monitoring thread checks whether the heartbeat of each node has timed out.
4. **State update**: Update node states according to heartbeat information (normal/failed/recovered).

**Key parameters of heartbeat mechanisms**:

| Parameter | Typical Value | Impact | Trade-off Considerations |
|------|--------|------|----------|
| **Heartbeat interval** | 1-5 seconds | Detection speed versus network overhead | Shorter intervals enable faster detection but increase network load |
| **Timeout threshold** | 3-5 times the heartbeat interval | False detection rate versus detection latency | Higher thresholds reduce false detections but slow detection |
| **Number of retries** | 2-3 attempts | Reliability versus complexity | Retries can mitigate the impact of network jitter |
| **Heartbeat payload** | Minimized | Performance impact | Transmit only essential information and avoid large packets |

**Practical application scenarios**:

| Scenario | Purpose of Heartbeats | Typical Configuration |
|------|----------|----------|
| **Cluster management** | Detect node liveness | Interval: 2 seconds, timeout: 6 seconds |
| **Load balancing** | Health checks | Interval: 5 seconds, timeout: 15 seconds |
| **Primary-replica databases** | Monitor the primary node | Interval: 1 second, timeout: 3 seconds |
| **Microservices governance** | Service discovery | Interval: 10 seconds, timeout: 30 seconds |

#### 6.3.2 Failure Detection Mechanisms

**Principles of failure detection**:

Failure detection is the higher-level logic built on heartbeat mechanisms. It determines whether a node has actually failed and triggers corresponding handling measures.

**Core failure detection workflow**:

```algorithm
Algorithm: Distributed Failure Detection
Input: Heartbeat timeout events, node state table
Output: List of failed nodes, list of recovered nodes

1. Heartbeat timeout handling
   IF a node's heartbeat times out:
       Mark the node as "suspected failed"
       Initiate the failure confirmation procedure

2. Failure confirmation mechanism
   Send probe messages to the suspected failed node
   IF N consecutive probes fail:
       Confirm node failure
       Update the node state to "failed"
       Trigger the failure handling procedure
   ELSE:
       Restore the node state to "normal"

3. Failure recovery detection
   IF a failed node resumes sending heartbeats:
       Verify the node's identity and state
       Update the node state to "recovered"
       Trigger the recovery handling procedure
```

**Failure detection strategies**:

| Strategy Type | Detection Method | Advantages | Disadvantages | Application Scenarios |
|----------|----------|------|------|----------|
| **Timeout detection** | Detect heartbeat timeouts | Simple and fast | Potential false detections | Stable network environments |
| **Multiple confirmations** | Cross-validation by multiple nodes | High accuracy | High complexity | Business-critical systems |
| **Progressive detection** | Determine failures in stages | Balances accuracy and speed | Complex implementation | Large-scale clusters |
| **Adaptive detection** | Dynamically adjust detection parameters | High adaptability | Complex algorithms | Dynamic network environments |

**Failure types and handling**:

| Failure Type | Characteristics | Detection Method | Handling Strategy |
|----------|------|----------|----------|
| **Network partition** | Some nodes cannot communicate | Multipath detection | Allow the majority partition to continue providing service |
| **Node crash** | A node becomes completely unresponsive | Heartbeat timeout + probe confirmation | Remove the node from the cluster |
| **Process failure** | The node is alive but its service is malfunctioning | Application-layer health checks | Restart the service or switch nodes |
| **Performance degradation** | Slow responses without complete failure | Response time monitoring | Reduce workload or mark the node as slow |

**Key parameters of failure detection**:

| Parameter | Typical Value | Purpose | Tuning Recommendations |
|------|--------|------|----------|
| **Number of failure confirmation attempts** | 3-5 attempts | Reduce false detections | Increase the number of attempts when the network is unstable |
| **Probe interval** | 1/2 of the heartbeat interval | Rapid confirmation | Balance detection speed and network overhead |
| **Failure timeout** | 3-5 times the heartbeat interval | Failure determination threshold | Adjust according to business tolerance |
| **Recovery confirmation time** | 2-3 heartbeat cycles | Confirm node recovery | Avoid frequent state transitions |

**Practical application examples**:

| System | Failure Detection Implementation | Key Characteristics |
|------|--------------|----------|
| **Zookeeper** | Session timeout + election mechanism | Strong consistency guarantees |
| **Consul** | Health checks + Gossip protocol | Combination of multiple detection methods |
| **Kubernetes** | Liveness probes + readiness probes | Application-layer failure detection |
| **Elasticsearch** | Node discovery + primary node election | Automatic failover |

**Performance considerations for failure detection**:

Trade-off between detection accuracy and detection speed:
- Rapid detection: Reduces the duration of failure impact but may increase false detections.
- Accurate detection: Reduces the false detection rate but may prolong failure detection time.
- Best practice: Adopt layered detection, performing rapid detection first and then precise confirmation.

### 6.4 Leader Election

#### 6.4.1 Bully Algorithm

**Principles of the Bully algorithm**:

The Bully algorithm is a distributed leader election algorithm based on node ID priorities, with the following characteristics:

- **Priority mechanism**: The higher a node's ID, the higher its priority for becoming the leader.
- **Active election**: Any node can initiate an election when it detects a leader failure.
- **Upward inquiry**: A node first asks all nodes with higher IDs whether they are willing to become the leader.
- **Self-promotion**: If no higher-priority node responds, the initiating node becomes the leader.
- **Result broadcasting**: The new leader broadcasts the election result to all nodes.

**Core algorithm (pseudocode)**:

```algorithm
Algorithm: Bully Leader Election
Input: Node ID, list of all nodes
Output: Elected leader

1. Initiate an election
   IF no current leader is detected:
       Send an "ELECTION" message to all nodes with higher IDs

2. Handle responses
   IF an "OK" response is received:
       Wait for the new leader's "COORDINATOR" message
   ELSE IF no response is received:
       Become the leader
       Send a "COORDINATOR" message to all other nodes

3. Receive an election message
   IF an election message is received from a node with a lower ID:
       Reply with "OK"
       Initiate an election as well

4. Receive a coordinator message
   Accept the new leader
   Update local leader information
```

**Analysis of algorithm characteristics**:

| Characteristic | Advantages | Disadvantages | Application Scenarios |
|------|------|------|----------|
| **Simplicity** | Algorithm logic is simple and easy to understand | - | Small-scale clusters |
| **Determinism** | Always elects the node with the highest ID | May not be the optimal choice | Nodes with similar capabilities |
| **Message complexity** | O(n²) messages | High network overhead | Good network conditions |
| **Failure recovery** | Can handle leader failure | Relatively long recovery time | Environments with low failure rates |

**Practical application scenarios**:

| Application | Reason for Use | Typical Configuration |
|------|----------|----------|
| **Primary-replica databases** | Requires a clearly designated primary node | 3-5 nodes |
| **Distributed locks** | Requires a coordinator role | Election timeout: 5 seconds |
| **Cluster management** | Simple leader selection | Heartbeat interval: 2 seconds |
| **Microservices coordination** | Service discovery and configuration | Coordinator timeout: 10 seconds |

#### 6.4.2 Raft Algorithm

**Principles of the Raft algorithm**:

Raft is a consensus algorithm designed for understandability. It decomposes the consensus problem into three relatively independent subproblems: leader election, log replication, and safety.

**Core concepts**:

- **Node state**: Each node is in one of three states: Follower, Candidate, or Leader.
- **Term**: A logical clock used to detect stale information and resolve conflicts.
- **Election timeout**: The maximum time a Follower waits for a heartbeat.
- **Randomization**: Randomized election timeouts are used to avoid split votes.

**State transition mechanism**:

```algorithm
Algorithm: Raft Leader Election
Input: Node state, current term, election timeout
Output: New leader

1. Follower state
   IF the election timeout expires and no heartbeat has been received:
       Transition to Candidate
       Increment the current term
       Vote for itself
       Send vote requests to other nodes

2. Candidate state
   IF a majority of votes is received:
       Transition to Leader
       Send heartbeat messages
   ELSE IF a message with a higher term is received:
       Transition to Follower
   ELSE IF the election timeout expires:
       Start a new election round

3. Leader state
   Periodically send heartbeat messages
   IF a message with a higher term is received:
       Transition to Follower
```

**Characteristics of the Raft algorithm**:

| Characteristic | Description | Advantage | Application Scenarios |
|------|------|------|----------|
| **Strong consistency** | Guarantees strong consistency of the log | Safe and reliable data | Finance, databases |
| **Understandability** | Clear and simple algorithm logic | Easy to implement and debug | Engineering projects |
| **Partition tolerance** | Can handle network partitions | High availability | Distributed storage |
| **Performance optimization** | Batching, pipelining | High throughput | Large-scale systems |

**Detailed explanation of the election process**:

1. **Initial state**: All nodes are Followers.
2. **Timeout trigger**: A Follower that receives no heartbeat within the election timeout becomes a Candidate.
3. **Election initiation**: The Candidate increments its term number, votes for itself, and requests votes from other nodes.
4. **Voting rule**: Each node votes for at most one candidate per term.
5. **Obtaining a majority**: The Candidate becomes the Leader after receiving a majority of votes.
6. **Heartbeat maintenance**: The Leader periodically sends heartbeats to maintain its authority.

**Practical application examples**:

| System | Application Scenario | Configuration Parameters | Performance Characteristics |
|------|----------|----------|----------|
| **etcd** | Kubernetes configuration storage | Election timeout: 1s | 10k ops/s |
| **Consul** | Service discovery and configuration | Heartbeat interval: 200ms | High availability |
| **TiKV** | Distributed KV storage | Batch size: 64MB | Low latency |
| **CockroachDB** | Distributed database | Replica count: 3-5 | Strong consistency |

#### 6.4.3 Ring Algorithm

**Principles of the Ring algorithm**:

The Ring algorithm is a distributed election algorithm based on a ring topology. It elects a leader by passing election messages around the ring.

**Core mechanisms**:

- **Ring topology**: Nodes form a ring structure according to a logical ordering.
- **Message passing**: Election messages are forwarded in the direction of the ring.
- **ID comparison**: The node with the highest ID is selected as the leader.
- **Message termination**: The election ends when the message returns to its initiator.

**Algorithm workflow**:

```algorithm
Algorithm: Ring Leader Election
Input: Node ID, next node in the ring
Output: Elected leader

1. Initiate an election
   Create election message M = {initiator_ID, current_max_ID}
   Send the message to the next node in the ring

2. Process the election message
   IF message initiator == local node ID:
       Election ends; current maximum ID identifies the leader
   ELSE IF local node ID > maximum ID in the message:
       Update the maximum ID in the message to the local node ID

   Forward the message to the next node

3. Leader notification
   The new leader sends an "ELECTED" message to all nodes in the ring
   Other nodes update their local leader information
```

**Analysis of algorithm characteristics**:

| Characteristic | Advantages | Disadvantages | Application Scenarios |
|------|------|------|----------|
| **Message complexity** | O(n) linear complexity | Requires a ring topology | Peer-to-peer networks |
| **Fault tolerance** | Can handle single-point failures | Fails when the ring is broken | Stable networks |
| **Fairness** | All nodes have equal opportunities | Relatively long election time | Small-scale clusters |
| **Ease of implementation** | Clear logic, easy to implement | Complex topology maintenance | Specific applications |

#### 6.4.4 Distributed Lock-Based Election

**Principles of distributed lock-based election**:

Distributed lock-based leader election is the most commonly used election method in modern distributed systems. It relies on external coordination services (such as ZooKeeper, etcd, and Consul) to implement the election process.

**Core ideas**:

- **External coordination**: Rely on a dedicated coordination service to provide distributed locking functionality.
- **Lock contention**: Multiple candidates simultaneously attempt to acquire the same distributed lock.
- **Lock holder**: The node that successfully acquires the lock becomes the leader.
- **Lease mechanism**: Maintain leadership through a lease mechanism.

**Core algorithm (pseudocode)**:

```algorithm
Algorithm: Distributed Lock-Based Leader Election
Input: Node ID, lock path, lease duration
Output: Election result

1. Initiate election
   FOR each candidate node:
       Attempt to acquire the distributed lock (lock path + node ID)
       Set the lock lease duration

2. Lock contention
   IF the lock is successfully acquired:
       Become the leader
       Periodically renew the lock lease
       Perform leader duties
   ELSE:
       Watch for lock release events
       Wait for the next election opportunity

3. Maintain leadership
   WHILE the node is the leader:
       Periodically renew the lock lease (1/3 of the lease duration)
       IF renewal fails:
           Relinquish leadership
           Participate in the election again

4. Failure handling
   IF the leader fails:
       The lock automatically expires and is released
       Other nodes detect the lock release
       Restart the election process
```

**Analysis of algorithm characteristics**:

| Characteristic | Advantages | Disadvantages | Application Scenarios |
|------|------|------|----------|
| **Reliability** | Relies on mature coordination services | Increases system complexity | Production environments |
| **Consistency** | Strong consistency guarantees | Relatively high performance overhead | Finance, databases |
| **Scalability** | Supports large-scale clusters | The coordination service becomes a bottleneck | Large-scale systems |
| **Fault tolerance** | Automatic failure detection and recovery | Depends on external service availability | Highly available systems |

**Comparison of technical implementations**:

| Implementation | Current Version | Core Mechanism | Advantages | Disadvantages | Application Scenarios |
|----------|----------|----------|------|------|----------|
| **ZooKeeper** | 3.9.x | Ephemeral sequential nodes | Strong consistency, mature and stable | Complex operations and maintenance, moderate performance | Systems with stringent consistency requirements |
| **etcd** | 3.5.x | Leases + transactions | Good performance, simple API | Relatively new, smaller ecosystem | Cloud-native applications, Kubernetes |
| **Consul** | 1.17.x | Sessions + KV storage | Rich functionality, ease of use | High memory consumption | Microservices architectures |
| **Redis** | 7.2.x | Redlock algorithm | Extremely high performance, simple deployment | Weaker consistency | Performance-critical scenarios |

**Practical application scenarios**:

| Application | Reason for Use | Typical Configuration |
|------|----------|----------|
| **Kubernetes controllers** | Prevent multiple controllers from operating simultaneously | etcd lease: 15s |
| **Database primary-replica failover** | Ensure that there is only one primary node | ZooKeeper session: 30s |
| **Distributed task scheduling** | Prevent duplicate task execution | Lock timeout: 60s |
| **Microservices configuration center** | Ensure consistency of configuration updates | Consul session: 10s |

**Performance characteristics**:

| System | Election Latency (3 Nodes) | Availability | Consistency Guarantee | Protocol/Mechanism Description |
|------|-------------------|--------|------------|---------------|
| **ZooKeeper** | ~25-60s | 99.9% | Strong consistency | ZAB protocol; requires a majority of nodes and is substantially affected by network conditions and workload |
| **etcd** | ~1-5s | 99.9% | Strong consistency | Raft protocol; requires a majority of nodes; default election timeout: 1s |
| **Consul** | ~500ms-2s | 99.9% | Strong consistency | Raft protocol; requires a majority of nodes; default leader lease: 500ms |
| **Redis** | ~5-30s | 99.5% | Eventual consistency | Sentinel majority voting mechanism; depends on a majority of instances; asynchronous replication |

**Notes on data sources**:
- ZooKeeper election latency data comes from official Apache ZooKeeper documentation and performance testing reports.
- etcd election latency data comes from the Raft protocol configuration description in the official etcd documentation.
- Consul election latency data comes from official HashiCorp Consul performance documentation.
- Redis Sentinel election latency data comes from official Redis documentation and community testing results.

#### 6.4.5 Algorithm Comparison and Selection

**Comprehensive comparison of the four algorithms**:

| Comparison Dimension | Bully Algorithm | Raft Algorithm | Ring Algorithm | Distributed Lock-Based Election |
|----------|------------|-----------|-----------|--------------|
| **Message complexity** | O(n²) | O(n) | O(n) | O(1) |
| **Election time** | Fast | Moderate | Relatively slow | Very fast |
| **Fault tolerance** | Moderate | Strong | Weak | Strong |
| **Implementation complexity** | Simple | Moderate | Simple | Moderate |
| **Network requirements** | Full connectivity | Arbitrary topology | Ring topology | Arbitrary topology |
| **Consistency guarantee** | Weak | Strong | Moderate | Strong |
| **External dependencies** | None | None | None | Coordination service |
| **Scalability** | Poor | Good | Moderate | Very good |

**Selection guide**:

| Application Scenario | Recommended Algorithm | Rationale | Configuration Recommendations |
|----------|----------|----------|----------|
| **Small-scale clusters** | Bully | Simple and fast | 3-5 nodes |
| **Production environments** | Raft / Distributed locks | Strong consistency | Odd number of nodes |
| **Peer-to-peer networks** | Ring | Good fairness | Stable topology |
| **Highly available systems** | Raft / Distributed locks | Partition tolerance | Multiple replicas |
| **Real-time systems** | Bully / Distributed locks | Fast elections | Low-latency network |
| **Microservices architectures** | Distributed locks | Easy integration | External coordination service |
| **Cloud-native applications** | Distributed locks | Mature ecosystem | Kubernetes + etcd |

**Theoretical complexity analysis**:

| Algorithm Type | Time Complexity | Message Complexity | Fault Tolerance | Recommended Scenarios |
|---------|------------|------------|----------|----------|
| **Bully** | O(n) | O(n²) | Can tolerate < 50% failures | Small projects |
| **Raft** | O(log n) | O(n) | Can tolerate < 50% failures | Medium-sized projects |
| **Ring** | O(n) | O(n) | Fails when the ring is broken | Specialized topologies |
| **Distributed locks** | O(1) | O(1) | Depends on coordination service availability | Large projects |

**Note**: Here, n denotes the number of nodes in the system. Actual performance is affected by factors such as network latency, node processing capacity, and system workload. The theoretical complexity analysis is based on relevant academic literature [4][5].

**Technology selection decision tree**:

```text
Is an external coordination service available?
├─ Yes → Recommend distributed lock-based election
│   ├─ ZooKeeper → Strong consistency scenarios
│   ├─ etcd → Cloud-native scenarios  
│   ├─ Consul → Microservices scenarios
│   └─ Redis → High-performance scenarios
└─ No → Consider implementing an algorithm independently
    ├─ Number of nodes < 10 → Bully algorithm
    ├─ Strong consistency required → Raft algorithm
    └─ Ring network → Ring algorithm
```

Through consensus algorithms, data sharding and replication, failure detection, and leader election, we have established the core coordination mechanisms of distributed systems. However, in environments with unreliable networks, another critical problem remains: how can the idempotency of operations be ensured? This is the final line of defense for ensuring data consistency and business correctness in distributed systems.

### 6.5 Idempotency

#### 6.5.1 Concept and Importance of Idempotency

In distributed systems, the same operation may be executed multiple times because of network unreliability. **Idempotency** ensures that the result of repeatedly executing an operation is the same as executing it once.

**Idempotency handling** resembles a bank transfer receipt, ensuring that the same transaction is not executed repeatedly.

**Core concepts**:

- **Idempotency**: The result remains unchanged when the same operation is executed multiple times.
- **Idempotency key**: A unique identifier used to identify duplicate requests.
- **Result caching**: Store the results of previously processed requests to avoid redundant computation.

**Classification of idempotency**:

| Type | Definition | Examples | Implementation Method |
|------|------|----------|----------|
| **Inherent idempotency** | The operation is intrinsically idempotent | Query operations, setting absolute values | No special handling required |
| **Business-level idempotency** | Idempotency is ensured through business logic | Transfer operations, order creation | Unique keys, state checks |
| **Technical idempotency** | Idempotency is ensured through technical mechanisms | Message deduplication, API deduplication | Idempotency keys, version numbers |

#### 6.5.2 Idempotency Implementation Patterns

**Unique key-based idempotency implementation workflow**:

**Idempotency handling workflow:**

1. Generate a request identifier
   - Combine: User ID + operation type + parameters.
   - Generate: A unique idempotency key.

2. Check for duplicate requests
   - Query: Determine whether the request has already been processed.
   - Return: If it has already been processed, return the previous result directly.

3. Execute a new request
   - Process: Execute the actual business logic.
   - Cache: Store the processing result and timestamp.
   - Clean up: Periodically remove expired cache records.

**Key implementation considerations**:

| Consideration | Description | Points to Note |
|------|------|----------|
| **Key generation strategy** | Ensure that identical requests generate identical keys | Parameter ordering must be consistent |
| **Cache management** | Set an appropriate cache expiration time | Balance memory consumption and effectiveness |
| **Exception handling** | Failed requests should not be cached | Allow failed requests to be retried |
| **Concurrency control** | Handle race conditions among concurrent requests | Use locks or atomic operations |

#### 6.5.3 Idempotency Application Scenarios

**Analysis of typical application scenarios**:

| Scenario | Problem | Solution | Effect |
|------|------|----------|------|
| **Payment systems** | Network retries cause duplicate debits | Order number-based idempotency handling | Ensure that funds are debited only once |
| **Message queues** | Duplicate message delivery | Message ID-based deduplication | Avoid duplicate processing |
| **API calls** | Clients retry requests | Request signature-based idempotency | Ensure API stability |
| **Data synchronization** | Repeated execution of synchronization tasks | Data version-based checks | Avoid data inconsistency |

---

## 7. Core Technologies of Distributed Systems in Practice

### 7.1 Principles and Practice of Distributed Storage Technologies

Distributed storage is a foundational technology of distributed systems. By distributing data across multiple storage nodes, it achieves high availability, high scalability, and fault tolerance. This section uses **HDFS (Hadoop Distributed File System)** as the principal example to introduce the core technological principles of distributed storage.

#### 7.1.1 Data Sharding and Replication Strategies

**Principles of data sharding (Sharding)**:

Distributed storage systems divide large files into fixed-size data blocks to enable distributed data storage and parallel processing.

**Principal sharding strategies**:
- **Fixed-size sharding**: Divide data according to a fixed number of bytes (such as 128MB in HDFS); simple and load-balanced.
- **Hash sharding**: Partition data according to the hash value of the data key, resulting in uniform data distribution.
- **Range sharding**: Partition data according to ranges of data values, supporting range queries.

**HDFS sharding implementation**:
- Default data block size: 256MB (Hadoop 3.x), 128MB (Hadoop 2.x).
- Design consideration: Balance metadata overhead and parallelism.
- Distribution algorithms: Round-robin allocation, load-aware allocation, and network-topology-aware allocation.

**Replication strategies (Replication)**:

The replication mechanism ensures data reliability by storing replicas of the same data on multiple nodes.

**HDFS three-replica placement strategy**:
1. **First replica**: Place it on the node where the client resides or on a lightly loaded node.
2. **Second replica**: Place it on a randomly selected node in a different rack (rack-level fault tolerance).
3. **Third replica**: Place it on a different node in the same rack as the second replica.

**Trade-offs in replica count**:
- Single replica: No fault tolerance; lowest storage overhead.
- Two replicas: Tolerates 1 node failure; 2 times the storage overhead.
- Three replicas: Tolerates 2 node failures; 3 times the storage overhead (HDFS default).

#### 7.1.2 Metadata Management and Consistency Guarantees

**Metadata management models**:

Distributed storage systems must manage metadata for massive numbers of files. There are three principal management models:
- **Centralized management**: A single metadata server provides strong consistency but introduces a single point of failure (such as HDFS).
- **Distributed management**: Multiple metadata servers provide high availability but complicate consistency management (such as Ceph).
- **Hybrid model**: Hierarchical metadata management balances performance and availability.

**HDFS metadata management**:

**Core components**:
- **NameNode**: Manages the file system namespace and metadata.
- **DataNode**: Stores the actual data blocks and periodically reports its status to the NameNode.
- **Secondary NameNode**: Assists the NameNode with checkpoint operations.

**Metadata contents**:
1. **Namespace**: Hierarchical structure of files and directories, and file attributes.
2. **Block mapping**: Mapping between files and data blocks, and locations of block replicas.
3. **Node information**: DataNode status, lists of stored blocks, and network topology.

**Consistency guarantees**:

HDFS adopts a **strong consistency** model:
- **Write consistency**: Write once, read many times (WORM model).
- **Read consistency**: Strong consistency is guaranteed for closed files.
- **Replica consistency**: The write pipeline ensures synchronization of all replicas.

**High-availability design**:

**HDFS HA architecture**:
- **Active/Standby mode**: Active and standby NameNodes with automatic failover.
- **Shared storage**: Use QJM to store edit logs.
- **Failure detection**: ZooKeeper coordinates failure detection and failover.

#### 7.1.3 Failure Detection and Automatic Recovery

**Failure types**:

Distributed storage systems face various types of failures:
- **Node failures**: Server crashes and network disconnections.
- **Disk failures**: Hard drive damage and bad sectors.
- **Network partitions**: Switch failures and network congestion.
- **Data corruption**: Silent errors and transmission errors.

**Failure detection mechanisms**:

**1. Heartbeat detection (Heartbeat)**
- HDFS: Each DataNode sends a heartbeat to the NameNode every 3 seconds (default configuration).
- Heartbeats contain storage capacity, block reports, and node health status.
- A node is marked as failed if no heartbeat is received for more than 10 minutes (configurable to 5-30 minutes).

**2. Data integrity detection**
- **Checksum mechanism**: HDFS uses CRC32 to verify data integrity.
- **Periodic scanning**: Background processes periodically check the integrity of data blocks.
- **Read verification**: Verify checksums when reading data.

**Automatic recovery strategies**:

**1. Replica recovery**
- When insufficient replicas are detected, data is automatically copied from other replicas.
- Recovery workflow: Failure detection → Select source replica → Select target node → Data replication.

**2. Erasure coding recovery**
- Use erasure coding to balance storage overhead and recovery capability.
- Three replicas versus erasure coding: Storage overhead of 3 times versus 1.4-1.5 times.

#### 7.1.4 HDFS Application Scenarios

**Typical application patterns**:

**1. Big data storage and processing**
- **Log storage**: Large volumes of continuous writes of system logs and access logs.
- **Data warehouses**: Historical data analysis supporting batch queries.
- **Machine learning**: Storage of training datasets to support model training.
- **Backup and archiving**: Long-term storage of cold data at relatively low cost.

**2. Streaming data storage**
- Persistent storage of real-time data streams.
- Supports unified stream and batch processing.
- Typical architecture: Data source → Kafka → HDFS → Spark/Flink.

**Most suitable application scenarios**:
- **Large-file storage**: GB-scale files and PB-scale data volumes.
- **Sequential access**: Batch analytics and append-only log writes.
- **High throughput**: Big data analytics, backup and archiving.

**Unsuitable application scenarios**:
- **Small-file storage**: High memory pressure on the NameNode.
- **Low-latency access**: Relatively high random-access latency.
- **Frequent modifications**: Supports only appending, not modifying files.

**Ecosystem integration**:
- **MapReduce**: Batch computation with data locality optimization.
- **Spark**: In-memory computation and RDD caching.
- **Hive**: SQL queries and data warehousing.
- **HBase**: NoSQL database and real-time queries.
- **Flume**: Log collection and batch writes.

### 7.2 Distributed Computing Models and Scheduling

**Core challenge of distributed computing**: How to efficiently decompose large-scale computational tasks, distribute them across multiple nodes for parallel execution, and simultaneously ensure computational correctness, fault tolerance, and efficiency.

#### 7.2.1 Classification of Distributed Computing Models

**Principal distributed computing models**:

**1. Batch processing model**
- **Characteristics**: Offline processing of large datasets, high latency (minutes to hours).
- **Application scenarios**: Data analytics, ETL processing.
- **Representative systems**: MapReduce, Spark.

**2. Stream processing model**
- **Characteristics**: Real-time processing of data streams, low latency (milliseconds to seconds).
- **Application scenarios**: Real-time monitoring, event processing.
- **Representative systems**: Storm, Flink.

**3. In-memory computing model**
- **Characteristics**: Memory-based computation, extremely low latency.
- **Application scenarios**: Iterative algorithms, interactive queries.
- **Representative systems**: Spark, Ignite.

**MapReduce batch processing model**[8]:

**Core idea**: Divide and conquer (Divide and Conquer)
- Decompose large tasks into smaller tasks.
- Improve efficiency through parallel processing.
- Combine results to obtain the final answer.

**Two-stage processing model**:
- **Map stage**: Data transformation and filtering; stateless and parallelizable.
- **Reduce stage**: Data aggregation and summarization; stateful and requires synchronization.

**Example processing workflow (WordCount)**:
```
Input data → Map stage (parallel processing) → Shuffle & Sort → Reduce stage (aggregation) → Output results
```

**Comparison of different computing models**:

| Model | Data Input | Processing Method | Latency Characteristics | Fault-Tolerance Mechanism |
|------|----------|----------|----------|----------|
| **Batch processing** | Bounded datasets | Full-dataset processing | High latency | Recomputation |
| **Stream processing** | Unbounded data streams | Incremental processing | Low latency | Checkpoint recovery |
| **In-memory computing** | In-memory data | Rapid processing | Extremely low latency | In-memory recovery |

#### 7.2.2 Task Scheduling and Resource Management

**Core challenge of distributed computing**: How to efficiently allocate computational tasks and manage resources within a cluster while ensuring high system throughput and fairness.

**Key issues in distributed task scheduling**:

1. **Task decomposition and allocation**: Decompose large tasks into smaller tasks and determine which nodes will execute them.
2. **Resource management and allocation**: Allocate and dynamically adjust CPU, memory, and network bandwidth resources.
3. **Load balancing and data locality**: Avoid hotspot nodes and balance computational workloads against data transfer overhead.

**MapReduce task scheduling mechanism**:

**Scheduling architecture components**:
- **JobTracker**: Global scheduler responsible for job management and task allocation.
- **TaskTracker**: Node agent responsible for task execution and status reporting.
- **Task queue**: Manages tasks awaiting execution.
- **Resource monitoring**: Tracks node resource utilization.

**Data-locality scheduling strategies**:

| Locality Level | Description | Network Overhead | Scheduling Priority |
|------------|------|----------|------------|
| **Node Local** | The task and data are on the same node | None | Highest |
| **Rack Local** | The task and data are in the same rack | Intra-rack network | Moderate |
| **Off Switch** | The task and data are in different racks | Cross-rack network | Lowest |

**Task scheduling workflow**:
```
Job submission → Task decomposition → Resource assessment → Scheduling decision → Task allocation → Execution monitoring → Result collection
```

**Evolution of modern scheduling systems**:

**From MapReduce to YARN**:
- **Architectural improvements**: From a single JobTracker to a distributed ResourceManager.
- **Multi-tenancy support**: Supports concurrent execution of multiple applications.
- **Resource utilization**: From static slot allocation to dynamic resource allocation.

**Principal scheduler types**:
- **FIFO scheduler**: First in, first out; simple and fair.
- **Capacity Scheduler**: Queue-based resource allocation with multi-tenancy support.
- **Fair Scheduler**: Fair resource sharing and dynamic balancing.

#### 7.2.3 Fault Tolerance and Performance Optimization

**Fault-tolerance challenges in distributed computing systems**: In large-scale clusters, node failures are the norm rather than the exception. Systems must be capable of automatically detecting, isolating, and recovering from failures.

**1. Principal failure types and detection mechanisms**:
- **Node failures**: Detected through heartbeat mechanisms, with response times on the order of seconds.
- **Task failures**: Real-time monitoring of task status and immediate retries.
- **Data failures**: Checksum verification, with detection times on the order of minutes.
- **Network failures**: Connection timeout detection, with discovery times on the order of seconds.

**2. Core fault-tolerance strategies**:
- **Task retries**: Automatically re-execute failed tasks.
- **Node replacement**: Migrate tasks from failed nodes to healthy nodes.
- **Data replication**: Use backup data for rapid recovery.
- **Speculative execution**: Execute slow tasks in parallel to improve overall performance.

**Example of the MapReduce fault-tolerance mechanism**:

```
MapReduce fault-tolerance workflow:
1. Failure detection: TaskTracker heartbeats + JobTracker monitoring
2. Failure recovery:
   - Map task failure: Re-execute on another node
   - Reduce task failure: Read the Map output again
   - Speculative execution: Launch backup executions of slow tasks
3. Data protection: The HDFS replication mechanism ensures data safety
```

**Performance optimization strategies for distributed computing**:

**1. Data locality optimization**:
- **Node Local**: The task and data are on the same node, providing optimal performance.
- **Rack Local**: The task and data are in the same rack, providing good performance.
- **Off Switch**: Access across network switches, resulting in relatively poor performance.

**2. Principal optimization techniques**:
- **Combiner**: Map-side pre-aggregation, reducing network transfers by 50-90%.
- **Data compression**: Reduces I/O overhead by 30-70%.
- **Intelligent partitioning**: Addresses data skew and improves load balancing.
- **In-memory caching**: Reduces disk access and improves performance by 60-80%.

**3. Evolution of modern distributed computing systems**:

| System | Core Optimization | Principal Advantage | Application Scenarios |
|------|----------|----------|----------|
| **MapReduce** | Data locality | High throughput | Batch processing |
| **Spark** | In-memory computing | Low latency | Iterative computation |
| **Flink** | Stream processing | Real-time processing | Stream processing |

#### 7.2.4 Comparison and Selection of Distributed Computing Technologies

**Key factors in selecting distributed computing technologies**: Different computing models suit different application scenarios. Selecting an appropriate technology requires comprehensive consideration of factors such as data characteristics, performance requirements, and development costs.

**Comparison of mainstream distributed computing frameworks**:

| Framework | Current Version | Computing Model | Latency Characteristics | Application Scenarios | Core Advantages |
|------|----------|----------|----------|----------|----------|
| **MapReduce** | Hadoop 3.3.x | Batch processing | Minute-scale | Offline data analytics | Simple, reliable, high throughput |
| **Spark** | 3.5.x | Batch processing + stream processing | Second-scale | Machine learning, ETL | In-memory computing, rich ecosystem |
| **Flink** | 1.18.x | Stream processing + batch processing | Millisecond-scale | Real-time analytics, CEP | Low latency, state management |
| **Storm** | 2.6.x | Stream processing | Millisecond-scale | Real-time monitoring | Extremely low latency, event-driven |

**Key considerations for technology selection decisions**:

- **Assessment of data characteristics**: Data volume, real-time requirements, and processing complexity.
- **Performance requirements**: Latency tolerance, throughput requirements, and resource utilization.
- **Development, operations, and maintenance**: Learning costs, API usability, and operational complexity.
- **Ecosystem compatibility**: Existing technology stack, degree of tool integration, and community support.

**Trends in technological evolution**:

- **Unified stream and batch processing**: Unified computing engines simplify architectural complexity.
- **Cloud-native computing**: Serverless computing reduces operational and maintenance costs.
- **AI integration**: Intelligent scheduling optimization improves system performance.

### 7.3 Distributed Consistency and Coordination

**Distributed consistency and coordination** constitutes one of the core challenges of distributed systems, involving the maintenance of data consistency across multiple nodes and the implementation of essential functions such as distributed locks and service discovery. Using ZooKeeper as the principal case study, this section examines the design principles and practical implementation of distributed consistency algorithms and coordination mechanisms.

#### 7.3.1 Theoretical Foundations of Distributed Consistency

**Nature of the distributed consistency problem**: In a distributed environment, multiple nodes need to agree on a particular value or state, involving complex factors such as network latency, node failures, and message loss.

**Classification of consistency models**:

| Consistency Level | Characteristics | Performance | Typical Applications |
|------------|------|------|----------|
| **Strong consistency** | All nodes observe the same data simultaneously | Low | Financial transactions, configuration management |
| **Eventual consistency** | The system eventually reaches a consistent state | High | Social media, content delivery |
| **Weak consistency** | No guarantee of when consistency will be achieved | Very high | Caching, log collection |

**CAP theorem**: In distributed systems, consistency (Consistency), availability (Availability), and partition tolerance (Partition Tolerance) cannot all be achieved simultaneously.

| CAP Combination | Characteristics | Representative Systems | Trade-off Strategy |
|----------|------|----------|----------|
| **CP systems** | Strong consistency + partition tolerance | ZooKeeper, etcd | Sacrifice availability |
| **AP systems** | High availability + partition tolerance | Cassandra, DynamoDB | Sacrifice consistency |
| **CA systems** | Consistency + availability | Traditional RDBMS | No partition tolerance |

**Principal consistency algorithms**:

| Algorithm | Type | Fault Tolerance | Complexity | Application Systems |
|------|------|----------|--------|----------|
| **Paxos** | Consensus algorithm | f < n/2 | Complex | Chubby, Megastore |
| **Raft** | Consensus algorithm | f < n/2 | Simple | etcd, TiKV |
| **ZAB** | Atomic broadcast | f < n/2 | Moderate | ZooKeeper |
| **Gossip** | Eventual consistency | High fault tolerance | Simple | Cassandra, Consul |

**ZooKeeper's ZAB protocol**[11]:

The ZAB (ZooKeeper Atomic Broadcast) protocol is the core algorithm through which ZooKeeper achieves strong consistency. It comprises four phases:

- **Election phase**: Elect a Leader through a majority voting mechanism.
- **Discovery phase**: Collect Follower states and determine the most recent data.
- **Synchronization phase**: The Leader synchronizes data to all Followers.
- **Broadcast phase**: During normal service operation, requests are processed through two-phase commit.

**Core abstractions of distributed coordination**:

ZooKeeper provides a hierarchical namespace and supports several node types:

- **Persistent nodes**: Manually deleted; used for configuration information.
- **Ephemeral nodes**: Automatically deleted when the session ends; used for service registration.
- **Sequential nodes**: Automatically numbered; used for distributed locks.
- **Container nodes**: Deleted when they have no child nodes; used for dynamic grouping.

#### 7.3.2 Distributed Coordination Architecture Patterns

**Architectural challenges of distributed coordination systems**: In distributed environments, coordination services must balance multiple dimensions, including consistency, availability, and performance. Different architectural patterns suit different application scenarios.

**Comparison of mainstream distributed coordination architectures**:

| Architecture Pattern | Representative System | Consistency Level | Availability | Application Scenarios |
|----------|----------|------------|--------|----------|
| **Primary-replica architecture** | ZooKeeper | Strong consistency | Moderate | Configuration management, distributed locks |
| **Peer-to-peer architecture** | Consul | Strong consistency | High | Service discovery, health checks |
| **Hierarchical architecture** | etcd | Strong consistency | High | Kubernetes, container orchestration |
| **Federated architecture** | Eureka | Eventual consistency | Very high | Microservice registration and discovery |

**ZooKeeper primary-replica architecture design**:

ZooKeeper adopts a primary-replica architecture and ensures data consistency and system availability through a voting mechanism.

**Node roles and responsibilities**:

| Node Role | Primary Responsibilities | Voting Rights | Scaling Strategy |
|----------|----------|--------|----------|
| **Leader** | Write request processing, transaction coordination | Yes | Single node, not scalable |
| **Follower** | Read request processing, voting participation | Yes | Horizontal scaling |
| **Observer** | Read request processing, data synchronization | No | Horizontal scaling |

**Cluster size design**:

| Cluster Size | Fault Tolerance | Application Scenarios |
|----------|----------|----------|
| **3 nodes** | Tolerates 1 failure | Development and testing environments |
| **5 nodes** | Tolerates 2 failures | Production environments |
| **7 nodes** | Tolerates 3 failures | High-availability requirements |

**Leader election mechanism**:

The election process comprises four key states:

- **LOOKING**: Upon startup or Leader failure, send and receive votes.
- **FOLLOWING**: After discovering a valid Leader, synchronize data and process read requests.
- **LEADING**: After obtaining a majority of votes, coordinate transactions and process write requests.
- **OBSERVING**: When configured as an Observer, synchronize data and process read requests.

**Election decision factors** (in order of priority):

1. **epoch**: Higher values receive priority, preventing split-brain scenarios.
2. **zxid**: Higher transaction IDs receive priority, ensuring data freshness.
3. **myid**: Higher node IDs receive priority, breaking ties.

**Comparison of different coordination systems**:

| Characteristic | ZooKeeper (ZAB) | etcd (Raft) | Consul (Raft+Gossip) |
|------|-----------------|-------------|----------------------|
| **Election mechanism** | Compare zxid + myid | Randomized timeout + voting | Raft + node discovery |
| **Consistency** | Sequential consistency | Linearizable reads | Strong consistency |
| **Performance characteristics** | Good read performance | Good write performance | Balanced performance |
| **Application scenarios** | Hadoop ecosystem | Kubernetes | Service discovery |

**Architecture selection decisions**:

| Decision Dimension | ZooKeeper | etcd | Consul | Eureka |
|----------|-----------|------|--------|--------|
| **Consistency requirements** | Strong consistency | Strong consistency | Strong consistency | Eventual consistency |
| **Operational complexity** | Moderate | Low | Low | Very low |
| **Ecosystem integration** | Hadoop ecosystem | Kubernetes | HashiCorp stack | Spring Cloud |

#### 7.3.3 Distributed Coordination Application Patterns

**Core application patterns of distributed coordination**: Distributed coordination services have various application patterns in practical systems, each addressing a specific distributed systems problem.

**1. Distributed lock pattern**:

Distributed locking is the classic application pattern of distributed coordination. It resembles a queue ticketing system, ensuring mutually exclusive access to resources in a distributed environment.

**Principal implementation methods**:
- **ZooKeeper-based**: Ephemeral sequential nodes, strong consistency; suitable for scenarios requiring strong consistency.
- **Redis-based**: SET NX EX command, high performance; suitable for scenarios with stringent performance requirements.
- **Database-based**: Unique indexes, simplicity and reliability; suitable for simple scenarios.
- **etcd-based**: Lease mechanism, cloud-native compatibility; suitable for Kubernetes environments.

**Implementation principles of ZooKeeper distributed locks**:
1. Acquire the lock: The client creates an ephemeral sequential node. If it is the smallest node, the client acquires the lock; otherwise, it watches the preceding node.
2. Release the lock: Delete the ephemeral node. Subsequent nodes receive notifications and contend for the lock again.
3. Failure handling: Ephemeral nodes are automatically deleted when the session disconnects, avoiding deadlocks.

**2. Configuration management pattern**:

The configuration management pattern uses a distributed coordination service as a configuration center, enabling unified configuration management and dynamic configuration delivery.

**Configuration management architecture patterns**:
- **Push model**: Event watching, strong consistency, millisecond-scale updates; suitable for real-time configuration updates.
- **Pull model**: Periodic polling, eventual consistency, second-scale updates; suitable for batch configuration synchronization.
- **Hybrid model**: Combines push and pull approaches, with tunable consistency and latency; suitable for complex configuration scenarios.

**Hierarchical configuration management**:
- **Global configuration**: Affects all services, updated infrequently, centrally managed.
- **Service configuration**: Dedicated to an individual service, updated at a moderate frequency, with service autonomy.
- **Instance configuration**: Dedicated to an individual instance, updated frequently, managed at the instance level.

**3. Service registration and discovery pattern**:

The service registration and discovery pattern enables automatic service registration, discovery, and health management in distributed systems.

**Principal architecture patterns**:
- **Client-side discovery**: Systems such as ZooKeeper; clients query directly, suitable for traditional distributed systems.
- **Server-side discovery**: Load balancer proxy, suitable for cloud environments.
- **Service mesh**: Sidecar proxy pattern, suitable for microservice architectures.
- **DNS-based discovery**: Based on DNS queries, suitable for simple scenarios.

**Implementation of ZooKeeper service registration and discovery**:
1. Service registration: When a service starts, it creates an ephemeral node containing service metadata.
2. Service discovery: The client watches the service directory and obtains a list of available service instances.
3. Health checks: Utilize the properties of ephemeral nodes so that a node is automatically deleted when its service crashes.

#### 7.3.4 Comparison and Selection of Distributed Coordination Technologies

**Key factors in selecting distributed coordination technologies**: When selecting distributed coordination technologies, multiple dimensions must be considered comprehensively, including consistency requirements, performance needs, operational complexity, and ecosystem compatibility.

**Comparison of mainstream distributed coordination technologies**:

| Technology | Current Version | Consistency Algorithm | Performance Characteristics | Deployment Complexity | Ecosystem Support | Application Scenarios |
|------|----------|------------|----------|------------|----------|----------|
| **ZooKeeper** | 3.9.x | ZAB | Good read performance, moderate write performance | Moderate | Mature and extensive | Traditional distributed systems |
| **etcd** | 3.5.x | Raft | Balanced read and write performance | Low | Cloud-native ecosystem | Kubernetes, container orchestration |
| **Consul** | 1.17.x | Raft + Gossip | High availability | Low | Service mesh | Microservice architectures |
| **Eureka** | 2.0.x | AP model | High performance | Low | Spring ecosystem | Microservice registration and discovery |
| **Nacos** | 2.3.x | Raft + Distro | Excellent performance | Low | Alibaba ecosystem | Cloud-native microservices |

**Technology selection guide**:

**Configuration management scenarios**:
- **Strong consistency requirements**: ZooKeeper/etcd, providing strong consistency guarantees.
- **High-performance requirements**: Nacos/Apollo, with optimized read and write performance.
- **Cloud-native environments**: etcd/Consul, with containerization-friendly designs.
- **Spring ecosystem**: Nacos/Config Server, with a high degree of ecosystem integration.

**Service registration and discovery scenarios**:
- **Small scale (< 100 services)**: ZooKeeper, strong consistency, 3-node cluster.
- **Medium scale (100-1000 services)**: Consul/Nacos, balancing performance and consistency, 5-node cluster.
- **Large scale (> 1000 services)**: Eureka/Nacos, high availability, multi-data-center deployment.
- **Cloud-native environments**: etcd + Kubernetes, strong consistency, managed services.

**Technology selection decision framework**:

**Evaluation dimension weights**:
- **Consistency guarantees** (25%): Business requirements for data consistency.
- **Performance** (20%): Throughput and latency requirements.
- **Operational complexity** (15%): Deployment and maintenance costs.
- **Ecosystem compatibility** (20%): Degree of integration with the existing technology stack.
- **Community activity** (10%): Technology development and support.
- **Documentation completeness** (10%): Learning and usage costs.

**Summary of best practices**:
- **Architecture design**: Keep designs simple and reliable, avoiding overengineering.
- **Performance optimization**: Optimize incrementally, guided by benchmarking.
- **Operations management**: Automate operations and establish comprehensive monitoring and alerting.
- **Capacity planning**: Reserve redundant capacity and validate through stress testing.

Having mastered the core technologies of distributed storage, computing, and consistency coordination, distributed systems must also address communication and messaging between nodes. Effective communication mechanisms form the foundation of coordinated operation in distributed systems. They must not only ensure reliable message delivery but also handle complex conditions such as network latency and node failures.

### 7.4 Distributed Communication and Messaging

Communication and messaging in distributed systems are core mechanisms for system coordination, data exchange, and event-driven architectures. This section examines distributed communication models and messaging mechanisms in depth, using **Apache Kafka** as the principal case study to analyze the design principles and practical applications of modern distributed messaging systems.

#### 7.4.1 Distributed Communication Models

**Core challenges of distributed communication**: Network latency, node failures, message loss, duplicate delivery, and related issues.

**Principal communication models**:
- **Synchronous communication**: Request-response model; simple and intuitive but involves blocking waits; suitable for RPC calls.
- **Asynchronous communication**: Non-blocking messaging; high throughput but increased complexity; suitable for event-driven architectures.
- **Publish-subscribe**: Many-to-many message distribution; loosely coupled and scalable; suitable for event notifications.
- **Message queues**: Point-to-point messaging, reliable transmission, and load balancing; suitable for task distribution.

**Distributed message delivery semantics**:
- **At-Most-Once**: Messages may be lost but are not duplicated; highest performance; suitable for scenarios that tolerate data loss.
- **At-Least-Once**: Messages are not lost but may be duplicated; requires idempotent processing; suitable for most business scenarios.
- **Exactly-Once**: Messages are neither lost nor duplicated; complex to implement; suitable for critical business operations such as financial transactions.

**Core Kafka components**:
- **Producer**: Message producer, optimized through batch transmission and compression.
- **Consumer**: Message consumer, using a pull model and offset management.
- **Broker**: Message broker, providing partitioned storage and replication mechanisms.
- **ZooKeeper**: Coordination service for metadata management and failure detection.

**Kafka partitioning and replication strategies**:
- **Partitioning mechanisms**: Hash partitioning (keyed messages), round-robin partitioning (unkeyed messages), and custom partitioning.
- **Replication strategy**: Leader-Follower model, in-sync replica (ISR) set, and automatic failover.
- **Core advantages**: Parallel processing, load balancing, ordering guarantees, and fault tolerance.

#### 7.4.2 Messaging Mechanisms and Patterns

**Core mechanisms of messaging**: Address key issues such as message routing, load balancing, failure recovery, and ordering guarantees.

**Principal messaging patterns**:
- **Point-to-point queues**: One-to-one messaging; simple and reliable but with limited scalability; suitable for task distribution.
- **Publish-subscribe**: One-to-many message broadcasting; decoupled and scalable; suitable for event notifications.
- **Request-response**: Synchronous interaction model; strong consistency but involves blocking waits; suitable for API calls.
- **Stream processing**: Continuous data streams; high throughput and real-time processing but high complexity; suitable for real-time analytics.

**Kafka consumer group mechanism**:
- **Partition assignment strategies**: Range assignment, Round-Robin assignment, Sticky assignment, and Custom assignment.
- **Load balancing mechanism**: The optimal configuration of partition count and consumer count is a one-to-one assignment.
- **Failure recovery and rebalancing**: Automatically reassign partitions when a consumer fails, ensuring that messages are not lost.

**Message delivery quality guarantees**:
- **Parallel consumption**: Partition-level parallelism and multithreaded/multiprocess processing improve throughput.
- **Fault tolerance**: Automatic rebalancing, heartbeat detection, and a coordinator enable recovery after a brief pause.
- **Multiple subscriptions**: Multiple consumer groups with independent offset management support different business scenarios.
- **Ordering guarantees**: Ordering within a partition, with a single consumer per partition, limits parallelism but preserves order.

#### 7.4.3 Comparison of Distributed Messaging System Architectures

**Comparison of mainstream distributed messaging systems**:

| Messaging System | Current Version | Architectural Characteristics | Consistency Model | Performance Characteristics | Application Scenarios |
|----------|----------|----------|------------|----------|----------|
| **Apache Kafka** | 3.6.x | Distributed log architecture | Strong consistency within partitions | High throughput and low latency | Stream processing and log aggregation |
| **RabbitMQ** | 3.12.x | Traditional message queues | Strong consistency | Moderate throughput | Enterprise integration and RPC |
| **Apache Pulsar** | 3.1.x | Tiered architecture | Strong consistency | High throughput and multi-tenancy | Cloud-native applications |
| **Redis Streams** | 7.2.x | In-memory stream architecture | Eventual consistency | Extremely low latency | Real-time communication |
| **Amazon SQS** | Managed service | Cloud service architecture | Eventual consistency | Elastic scaling | Cloud-native applications |

**Core architectural features of Kafka**:
- **Storage architecture**: Partition logs, segment files, and indexing mechanisms (offset indexes and timestamp indexes).
- **Replication and consistency**: Leader-Follower model, ISR mechanism, and high watermark.
- **Performance optimization**: Batching, zero-copy, page cache, and compression algorithms (LZ4, Snappy, GZIP).

**Key Kafka performance tuning considerations**:
- **Producer optimization**:
  - Batch optimization: batch.size=16384-65536, linger.ms=5-100
  - Compression optimization: LZ4 (prioritize speed), GZIP (prioritize compression ratio), Snappy (balance).
  - Buffer optimization: buffer.memory=33554432 (32MB), max.block.ms=60000
  - Performance metrics: A single machine can achieve 100K+ msg/s, with network bandwidth of 1GB/s.
- **Consumer optimization**:
  - Fetch optimization: fetch.min.bytes=1-1048576, fetch.max.wait.ms=500
  - Concurrency optimization: One consumer thread per partition, with load balancing within the consumer group.
  - Offset management: enable.auto.commit=false; manual commits guarantee exactly-once processing.
  - Performance metrics: A single consumer can achieve 50K+ msg/s.

#### 7.4.4 Selection of Distributed Communication Technologies

**Technology selection decision framework**:
- **Core evaluation dimensions**: Performance requirements (throughput, latency, concurrency), consistency requirements, reliability requirements, scalability requirements, and operational complexity.
- **Evaluation methods**: Stress testing, benchmarking, business scenario analysis, failure drills, and capacity planning.

**Technology selection guide for different scenarios**:
- **High-throughput data stream processing**: Apache Kafka (partition-level parallelism, batching, persistent storage).
- **Low-latency real-time communication**: Redis Streams, Apache Pulsar (in-memory storage, push model, low latency).
- **Enterprise messaging integration**: RabbitMQ, Apache ActiveMQ (AMQP protocol, transaction support, flexible routing).
- **Cloud-native microservices**: Apache Pulsar, cloud services (multi-tenancy, elastic scaling, managed services).

**Consistency guarantee strategies**:
- **At-most-once**: Fire-and-forget, highest performance, possible message loss; suitable for log collection.
- **At-least-once**: Acknowledgment and retry mechanism, moderate performance, possible duplicates; suitable for general business processing.
- **Exactly-once**: Idempotency + transactions, high performance overhead, strict guarantees; suitable for financial transactions.

**Key Kafka consistency configuration considerations**:
- **High-performance mode**: acks=0, no acknowledgment guarantee, highest throughput.
- **Balanced mode**: acks=1, Leader acknowledgment, moderate latency.
- **High-reliability mode**: acks=all, acknowledgment from all replicas, highest latency.

#### 7.4.5 Distributed Communication Best Practices

**Architecture design best practices**:
- **Decoupled design**: Asynchronous communication and event-driven design using message queues and publish-subscribe patterns.
- **Fault-tolerant design**: Redundant backups and failure isolation using multiple replicas and circuit breaker mechanisms.
- **Elastic design**: Automatic scaling and load balancing, using partitioning and cluster management to handle traffic fluctuations.
- **Monitoring design**: End-to-end tracing and metric collection to enable log aggregation, monitoring, and alerting.

**Message design best practices**:
- **Standard message format**: Includes header (messageId, timestamp, version, source, type, correlationId), payload (business data), and metadata (retryCount, priority, ttl).
- **Message version management**: Support forward and backward compatibility.
- **Message idempotency**: Ensure that duplicate messages do not produce additional side effects.

**Performance optimization best practices**:
- **Producer optimization**: Batch transmission, compression algorithms (LZ4, Snappy, GZIP), partitioning strategies, and asynchronous transmission.
- **Consumer optimization**: Parallel consumption, batch fetching, offset management, and backpressure handling.

**Reliability guarantee strategies**:
- **At-Most-Once**: Transmission without retries, lowest performance cost; suitable for log collection.
- **At-Least-Once**: Acknowledgments + retries, moderate performance cost; suitable for general business processing.
- **Exactly-Once**: Idempotency + transactions, highest performance cost; suitable for financial transactions.

**Key operations and monitoring considerations**:
- **Performance metrics**: Throughput, latency, queue backlog, and error rate.
- **Resource metrics**: CPU utilization, memory utilization, disk I/O, and network I/O.
- **Business metrics**: Message count, consumption lag, partition balance, and replication factor.

**Failure handling strategies**:
- **Message loss**: Increase replication, enable acknowledgments, configure persistence, and establish monitoring and alerting.
- **Duplicate messages**: Idempotent design, deduplication mechanisms, and transaction processing.
- **Consumption lag**: Scale out consumers, optimize processing, perform capacity planning, and conduct performance testing.
- **Partition imbalance**: Repartitioning, load balancing, appropriate partition keys, and distribution monitoring.

**Practical examples of typical application scenarios**:
- **Log aggregation**: Kafka + ELK, high-throughput configuration, batch processing, and compressed storage.
- **Real-time analytics**: Kafka Streams, low-latency configuration, stream processing, and state management.
- **Microservice communication**: RabbitMQ/Pulsar, reliability configuration, asynchronous decoupling, and retries on errors.
- **Event sourcing**: Event Store/Kafka, persistence configuration, event versioning, and snapshot mechanisms.

### 7.5 Summary of Distributed System Design Patterns

This section summarizes the core patterns and best practices in distributed system design, providing a guiding framework for practical system design.

#### 7.5.1 Distributed System Architecture Patterns

**Layered Architecture**:
- **Presentation layer**: User interaction, API gateways, stateless design, horizontal scaling.
- **Business layer**: Business logic, service orchestration, service decomposition, interface design.
- **Data layer**: Data storage, cache management, data sharding, consistency guarantees.
- **Infrastructure layer**: Networking, storage, computing, resource abstraction, elastic scaling.

**Microservices Architecture**:
- **Core design principles**: Single responsibility, autonomy, decentralization, fault tolerance.
- **Service decomposition strategies**:
  - **Business domain**: Domain-driven design (DDD), identify bounded contexts, avoid excessive decomposition.
  - **Data model**: Database separation, an independent database per service, address data consistency.
  - **Team structure**: Conway's law, align teams with services and organizational structure.
  - **Technology stack**: Technology heterogeneity, select the most suitable technologies, control maintenance complexity.

**Event-Driven Architecture**:
- **Event producers**: User service (user registration events), order service (order creation events), payment service (payment completion events).
- **Event bus**: Message brokers (Kafka/RabbitMQ), event storage, routing rules.
- **Event consumers**: Notification service (send notifications), analytics service (data analytics), audit service (audit logs).

#### 7.5.2 Distributed Data Management Patterns

**Data Sharding**:
- **Horizontal sharding**: Partition data by rows; good scalability and load balancing; suitable for large data volumes and high concurrency.
- **Vertical sharding**: Partition data by columns; reduces I/O and improves cache efficiency; suitable for wide-table optimization and read-write separation.
- **Functional sharding**: Partition by business function; business isolation and independent scaling; suitable for microservices architectures.
- **Hybrid sharding**: Combine multiple strategies; high flexibility and performance optimization; suitable for complex business scenarios.

**Data Replication**:
- **Primary-replica replication**: Strong consistency, limited write performance; suitable for traditional databases.
- **Dual-primary replication**: Eventual consistency, good write performance; suitable for distributed caches.
- **Multi-primary replication**: Conflict resolution, high availability; suitable for globally distributed systems.

#### 7.5.3 Distributed Consistency Patterns

**Consensus algorithm patterns**:
- **Paxos**: Byzantine fault tolerance, high complexity; suitable for strong consistency requirements.
- **Raft**: Fail-stop failures, easy to understand; suitable for configuration management and log replication.
- **PBFT**: Byzantine fault tolerance, high performance overhead; suitable for blockchain and financial systems.

**Distributed transaction patterns**:
- **2PC**: Moderate complexity, high degree of blocking, strong consistency; suitable for traditional distributed databases.
- **3PC**: High complexity, non-blocking, strong consistency; suitable for high-availability requirements.
- **Saga**: Low complexity, good performance, eventual consistency; suitable for long-running microservice transactions.
- **TCC**: Moderate complexity, compensation overhead, eventual consistency; suitable for business compensation scenarios.

#### 7.5.4 Distributed System Reliability Patterns

**Fault-tolerant design patterns**:
- **Circuit breaker**: Fail fast, state-machine control; suitable for protecting service calls.
- **Retry mechanism**: Automatic recovery, exponential backoff; suitable for handling transient failures.
- **Degradation strategy**: Simplified functionality, fallback alternatives; suitable for protecting systems against overload.
- **Isolation mechanism**: Fault isolation, resource separation; suitable for multi-tenant systems.

**Monitoring and observability patterns**:
- **Metrics monitoring**: System metrics (CPU, memory, network, disk), business metrics (QPS, latency, error rate, saturation), custom metrics (business metrics, SLA metrics).
- **Log management**: Structured log formats, centralized log collection, log correlation analysis.
- **Distributed tracing**: Distributed tracing, call-chain correlation, performance bottleneck analysis.

#### 7.5.5 Distributed System Design Decision Framework

**Requirements analysis framework**:
- **Functional requirements**: Business functions and user scenarios influence architectural boundaries and service decomposition.
- **Performance requirements**: QPS, latency, and throughput influence technology selection and architecture design.
- **Reliability requirements**: Availability, consistency, and fault tolerance influence redundancy design and fault-tolerance mechanisms.
- **Scalability requirements**: User growth and data growth influence sharding strategies and elastic design.
- **Security requirements**: Authentication, authorization, and encryption influence security architecture and access control.

**Technology selection decision matrix**:
- **Evaluation criteria**: Performance, scalability, reliability, complexity, cost, ecosystem, team capabilities.
- **Scoring method**: Weight allocation (1-10), scoring (1-5), weighted scores, final ranking.

**Architectural trade-off analysis**:
- **Consistency versus availability**: Select according to business priorities, respecting CAP theorem constraints.
- **Performance versus complexity**: Balance performance requirements and team capabilities, considering development and maintenance costs.
- **Functionality versus time**: Adopt an MVP strategy, refine iteratively, and capitalize on market timing.
- **Build versus buy**: Analyze core competencies and balance control against cost.

**Risk assessment and mitigation**:
- **Technical debt**: Code reviews, refactoring plans.
- **Single points of failure**: Redundant design, failover.
- **Performance bottlenecks**: Performance testing, capacity planning.
- **Data loss**: Backup strategies, multiple replicas.
- **Security vulnerabilities**: Security audits, penetration testing.

**Implementation roadmap**:
- **First phase (3-6 months)**: Core functionality, infrastructure, a minimum viable system.
- **Second phase (6-12 months)**: Performance optimization, functionality refinement, a production-ready system.
- **Third phase (12+ months)**: Large-scale expansion, advanced features, an enterprise-grade system.

**Success metrics and monitoring**:
- **Performance metrics**: Response time < 100ms, throughput > 10K QPS.
- **Reliability metrics**: Availability 99.9%, error rate < 0.1%.
- **Business metrics**: User satisfaction > 4.5/5, ROI > 20%.
- **Operational metrics**: Daily deployments, MTTR < 1h.

**Continuous improvement mechanisms**:
- Regular architecture reviews, technical debt management, performance benchmarking, post-incident analysis, and technology trend tracking.

---

## 8. Summary of Core Knowledge

Throughout this document, we have systematically examined the core concepts, theoretical foundations, and practical applications of distributed systems:

### 8.1 Fundamental Concepts

| Concept | Core Characteristics | Key Value |
|------|----------|----------|
| **Definition of a distributed system** | Multiple independent computers collaborate to complete tasks | Provides a unified system view and services |
| **Transparency** | Hides distributed complexity and provides a unified interface | Simplifies user interaction and reduces development complexity |
| **Scalability** | Horizontal scaling capability, support for workload growth | Accommodates business growth and increases system capacity |
| **Architecture patterns** | Client-server, P2P, hybrid architectures | Select an appropriate architecture according to application scenarios |

### 8.2 Core Challenges

| Challenge | Nature of the Problem | Solution Approach |
|------|----------|----------|
| **Network unreliability** | Network partitions, latency, and packet loss | Timeout retries, redundant communication, failure detection |
| **Clock synchronization** | Physical clock discrepancies and difficulties in event ordering | Logical clocks, vector clocks, NTP synchronization |
| **Distributed transactions** | Difficulty guaranteeing ACID properties across nodes | Two-phase commit, compensating transactions, eventual consistency |
| **Load distribution** | Challenges in distributing data and requests uniformly | Consistent hashing, load balancing, dynamic sharding |

### 8.3 Theoretical Foundations

| Theory | Core Content | Practical Value |
|------|----------|----------|
| **CAP theorem** | Choose two of consistency, availability, and partition tolerance | Guides trade-off decisions in system architecture design |
| **BASE theory** | Basically available, soft state, eventually consistent | Provides implementation strategies for large-scale systems |
| **Consistency models** | Hierarchy from strong consistency to eventual consistency | Select an appropriate consistency level according to business requirements |

### 8.4 Core Mechanisms

| Mechanism | Purpose | Typical Implementations |
|------|------|----------|
| **Consensus algorithms** | Ensure data consistency across multiple nodes | Raft, Paxos, PBFT |
| **Data sharding** | Enable horizontal system scaling | Consistent hashing, range sharding |
| **Failure detection** | Detect and handle failures promptly | Heartbeat mechanisms, lease mechanisms |
| **Idempotency** | Ensure operations can be executed repeatedly | Unique keys, version control |

### 8.5 Areas of Technical Practice

| Technical Area | Core Technologies | Typical Applications |
|----------|----------|----------|
| **Distributed storage** | Data sharding, replica management, metadata services | HDFS, GFS, Ceph |
| **Distributed computing** | Task scheduling, resource management, fault recovery | MapReduce, Spark, Flink |
| **Distributed consistency** | Consensus algorithms, coordination services, configuration management | ZooKeeper, etcd, Consul |
| **Distributed communication** | Message queues, publish-subscribe, stream processing | Kafka, RabbitMQ, Pulsar |
| **System design patterns** | Architecture patterns, data patterns, reliability patterns | Microservices, event-driven design, CQRS |

### 8.6 Summary and Recommendations for Further Study

Through studying these lecture notes, we have systematically mastered the complete body of distributed systems knowledge: from fundamental concepts to core challenges, and from theoretical foundations to practical technologies. This establishes a solid foundation for subsequent in-depth research and practical applications.

#### 8.6.1 Summary of Learning Outcomes

After studying this course, you should have mastered:

1. **Theoretical foundations**: Core theories such as the CAP theorem, BASE theory, and consistency models.
2. **Key mechanisms**: Technical mechanisms such as consensus algorithms, data sharding, failure detection, and idempotency.
3. **Practical skills**: Core technologies in distributed storage, computing, consistency, and communication.
4. **Systems thinking**: The ability to analyze and design distributed system architectures from a holistic perspective.

#### 8.6.2 Recommendations for Further Study

To further develop theoretical knowledge and practical capabilities in distributed systems, the following learning path is recommended:

**1. Deepen theoretical knowledge**
- Study classic papers in depth: GFS, MapReduce, Raft, Paxos, and others.
- Study advanced consistency theory: Mathematical proofs of linearizability, causal consistency, and eventual consistency.
- Master formal verification methods for distributed systems.

**2. Practical projects**
- Implement a simplified distributed storage system (such as Mini-HDFS).
- Develop a distributed consensus system based on the Raft algorithm.
- Build a complete application system using a microservices architecture.

**3. Frontier technologies**
- Cloud-native technology stack: Kubernetes, Docker, Service Mesh.
- Stream computing systems: Advanced applications of Apache Flink and Apache Storm.
- Blockchain technology: Distributed ledgers and smart contracts.

**4. Academic research directions**
- Optimization of distributed machine learning systems.
- Collaboration between edge computing and cloud computing.
- Distributed system security and privacy protection.
- Applications of emerging hardware (such as NVM and RDMA) in distributed systems.

---

## References

[1] Tanenbaum, A. S., & Van Steen, M. (2017). *Distributed Systems: Principles and Paradigms* (3rd ed.). Pearson Education.

[2] Coulouris, G., Dollimore, J., Kindberg, T., & Blair, G. (2011). *Distributed Systems: Concepts and Design* (5th ed.). Addison-Wesley.

[3] Brewer, E. A. (2000). Towards robust distributed systems. In *Proceedings of the 19th Annual ACM Symposium on Principles of Distributed Computing (PODC '00)*, pp. 7-10. ACM.

[4] Lamport, L. (1978). Time, clocks, and the ordering of events in a distributed system. *Communications of the ACM*, 21(7), 558-565.

[5] Ongaro, D., & Ousterhout, J. (2014). In search of an understandable consensus algorithm. In *Proceedings of the 2014 USENIX Annual Technical Conference (USENIX ATC '14)*, pp. 305-319.

[6] Lamport, L. (1998). The part-time parliament. *ACM Transactions on Computer Systems (TOCS)*, 16(2), 133-169.

[7] Castro, M., & Liskov, B. (1999). Practical Byzantine fault tolerance. In *Proceedings of the Third Symposium on Operating Systems Design and Implementation (OSDI '99)*, pp. 173-186.

[8] Dean, J., & Ghemawat, S. (2008). MapReduce: Simplified data processing on large clusters. *Communications of the ACM*, 51(1), 107-113.

[9] Ghemawat, S., Gobioff, H., & Leung, S. T. (2003). The Google file system. In *Proceedings of the 19th ACM Symposium on Operating Systems Principles (SOSP '03)*, pp. 29-43.

[10] Burrows, M. (2006). The Chubby lock service for loosely-coupled distributed systems. In *Proceedings of the 7th Symposium on Operating Systems Design and Implementation (OSDI '06)*, pp. 335-350.

[11] Hunt, P., Konar, M., Junqueira, F. P., & Reed, B. (2010). ZooKeeper: Wait-free coordination for Internet-scale systems. In *Proceedings of the 2010 USENIX Annual Technical Conference (USENIX ATC '10)*, pp. 11-25.

[12] Zaharia, M., Chowdhury, M., Franklin, M. J., Shenker, S., & Stoica, I. (2010). Spark: Cluster computing with working sets. In *Proceedings of the 2nd USENIX Conference on Hot Topics in Cloud Computing (HotCloud '10)*, pp. 10-16.

[13] Carbone, P., Katsifodimos, A., Ewen, S., Markl, V., Haridi, S., & Tzoumas, K. (2015). Apache Flink: Stream and batch processing in a single engine. *Bulletin of the IEEE Computer Society Technical Committee on Data Engineering*, 36(4), 28-38.

[14] Fidge, C. J. (1988). Timestamps in message-passing systems that preserve the partial ordering. In *Proceedings of the 11th Australian Computer Science Conference*, pp. 56-66.

[15] Gilbert, S., & Lynch, N. (2002). Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services. *ACM SIGACT News*, 33(2), 51-59.

[16] Tel, G. (2000). *Introduction to Distributed Algorithms* (2nd ed.). Cambridge University Press.

[17] Lynch, N. A. (1996). *Distributed Algorithms*. Morgan Kaufmann Publishers.
