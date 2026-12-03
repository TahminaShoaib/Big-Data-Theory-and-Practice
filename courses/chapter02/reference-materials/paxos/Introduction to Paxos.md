# Paxos Explained in Detail: The Theoretical Foundations of Distributed Consensus

This document provides systematic instructional material on the Paxos algorithm. It comprehensively introduces the design philosophy, core principles, and mathematical proofs of Paxos as a cornerstone of distributed consensus. Starting with the fundamental challenges of distributed systems, it examines algorithmic variants such as Basic Paxos and Multi-Paxos in depth and explains their applications in distributed computing, enabling readers to construct a complete theoretical framework.

By studying this document, readers will be able to:

1. **Understand the core problem**: Master the nature of distributed consensus, the FLP impossibility theorem, and the theoretical breakthrough represented by Paxos.
2. **Master algorithmic principles**: Develop an in-depth understanding of the two-phase protocol, role model, and safety proofs of Basic Paxos.
3. **Master advanced variants**: Understand the design principles and performance trade-offs of optimized algorithms such as Multi-Paxos and Fast Paxos.
4. **Understand engineering implementations**: Learn about engineering improvements and practical applications of Paxos in systems such as Chubby and ZooKeeper.
5. **Establish theoretical foundations**: Understand fundamental distributed systems concepts such as quorum mechanisms and state machine replication (SMR).
6. **Develop analytical skills**: Acquire methodologies for analyzing the correctness, liveness, and fault tolerance of distributed algorithms.
7. **Extend the boundaries of knowledge**: Establish a foundation for advanced study of other consensus algorithms, such as Raft and ZAB, and distributed database internals.

**Version notes**:

- Theoretical baseline: Based on Lamport's classic papers, "The Part-Time Parliament" and "Paxos Made Simple."
- Algorithm variants: Covers mainstream variants including Basic Paxos, Multi-Paxos, Fast Paxos, and EPaxos.
- Notation conventions:
  - Role definitions: Standard terminology such as Proposer, Acceptor, and Learner is used.
  - Phase descriptions: The two phases are consistently described using Prepare/Promise and Accept/Accepted.
- This document focuses on theoretical derivation and algorithmic logic; engineering implementations are explained using concrete examples.

---

## 1. Introduction

This chapter comprehensively introduces the background of distributed consensus, its core challenges, and the historical significance of the Paxos algorithm. Beginning with practical problems faced by distributed systems, we analyze the theoretical and engineering importance of consensus and review the evolution of Paxos from its original proposal to widespread adoption. By studying this chapter, readers will gain a broad understanding of distributed consensus and establish a foundation for understanding the details of Paxos.

By studying this chapter, readers will be able to:

1. **Understand system challenges**: Gain a thorough understanding of fundamental challenges in distributed systems, including node failures and network partitions.
2. **Master the nature of the problem**: Understand the foundational role and theoretical difficulties of consensus in distributed systems.
3. **Understand the historical development**: Become familiar with the historical origins, theoretical breakthroughs, and subsequent evolution of Paxos.
4. **Establish a clear learning path**: Understand the organizational structure of this document and develop a systematic learning plan.

### 1.1 Challenges and Opportunities in Distributed Systems

In modern computing environments, **distributed systems** have become the core infrastructure supporting large-scale applications. From cloud computing platforms to blockchain networks, and from distributed databases to microservice architectures, distributed systems are ubiquitous. However, distributed environments also introduce considerable challenges.

First is the prevalence of **node failures**. In clusters that routinely contain thousands of servers, hardware failures, software crashes, and network interruptions occur almost continuously. Such unpredictable failures require exceptionally strong fault-tolerance capabilities. Second, **network partitions** may divide a cluster into mutually disconnected subsets, creating the difficult "split-brain problem" and making data consistency difficult to maintain. Furthermore, network unreliability means that **message delays and losses** are commonplace, and uncertainty in message transmission greatly increases coordination difficulty. **Concurrency conflicts** arising when multiple nodes operate on shared resources simultaneously, together with **ordering problems** caused by the absence of a global clock, make maintaining data consistency in distributed environments particularly difficult.

Nevertheless, these severe challenges have created substantial opportunities for development. To address these problems, academia and industry have conducted extensive theoretical research and engineering practice, accelerating advances in fault-tolerant computing, consistency theory, and distributed algorithms [16,17,18]. The **Paxos algorithm** emerged in this context, providing a comprehensive theoretical foundation and an elegant practical solution to the fundamental problem of distributed consensus [1,2]. It became an indispensable cornerstone of distributed system design.

### 1.2 The Importance of the Consensus Problem

Consensus is a fundamental problem in distributed systems theory, and its importance extends throughout both theoretical research and engineering applications.

From a **theoretical perspective**, consensus is the cornerstone of reliable distributed systems. Whether performing simple state synchronization or complex transaction processing, systems fundamentally depend on agreement among nodes. However, consensus is an exceptionally complex problem. The famous FLP impossibility theorem demonstrates that in an asynchronous environment where node failures are possible, no deterministic algorithm can guarantee consensus within finite time. This theoretical limitation establishes a formidable barrier to algorithm design and makes finding practical consistency protocols a highly challenging subject.

Despite these theoretical challenges, consensus algorithms play an indispensable role in **practical applications**. In **distributed databases**, they ensure strong consistency across data replicas and are key to implementing ACID transactions. In **configuration management** systems, they ensure that all nodes obtain identical configuration information. In cluster management, they are used for **leader election**, selecting a unique coordinator to avoid conflicting decisions. In the **state machine replication** model, they ensure that multiple state machines execute operations in the same order, thereby achieving high availability. In emerging **blockchain technologies**, consensus mechanisms are central to achieving agreement on transaction order and validity in decentralized networks.

The central challenge of consensus is therefore to enable distributed nodes to agree on a value in an asynchronous, unreliable network environment while tolerating the failure of some nodes. This apparently simple problem involves profound theoretical trade-offs and requires finding an appropriate balance between safety and liveness [3,4,16].

### 1.3 Historical Background of the Paxos Algorithm

The history of Paxos is remarkable. It was first conceived in 1989 by Turing Award recipient **Leslie Lamport**. To make this otherwise dry mathematical algorithm easier to understand, Lamport creatively used the **parliamentary system of the ancient Greek island of Paxos** as a metaphor, describing how a part-time parliament reached consensus on decrees transmitted by messengers. Although the paper entitled "**The Part-Time Parliament**" [1] was not formally published until 1998, its core idea—**Basic Paxos**—had already established the theoretical foundations of distributed consensus.

Over the subsequent decades, the Paxos family developed extensively. From the formulation of the FLP impossibility theorem in 1985 [3], to the conception of Paxos in 1989, and then Lamport's publication of "**Paxos Made Simple**" in 2001 [2], explaining the algorithm in simpler language, Paxos gradually became accessible and widely understood and accepted. To address the limited efficiency of Basic Paxos for repeated consensus, **Multi-Paxos** [5] emerged, optimizing message exchanges. Subsequently, **Fast Paxos** further reduced communication rounds, while **EPaxos** [10] explored leaderless parallel consensus. The publication of the **Raft** algorithm in 2014 [6], with its greater ease of understanding and implementation, further promoted the adoption of consensus algorithms.

The introduction of Paxos was a milestone. Under the constraints of the FLP impossibility theorem, it ingeniously identified a practical path forward, **overcoming a theoretical bottleneck**. It also established the classic design pattern of a **two-phase protocol** (Prepare/Promise, Accept/Accepted), which became a reference model for numerous subsequent consensus algorithms. Paxos can thus be regarded as establishing a solid **theoretical foundation** for all subsequent consensus algorithms.

Paxos has also had a profound impact on engineering practice. Google's **Chubby** [8] system was the first large-scale engineering implementation of Paxos and demonstrated its feasibility in industrial environments. Although the ZAB protocol used by Apache **ZooKeeper** [9] differs in its details, its fundamental ideas were strongly influenced by Paxos, and ZooKeeper became a ubiquitous coordination service in the big data ecosystem. Today, from traditional distributed databases to emerging blockchain systems, Paxos and its variants extensively support modern Internet infrastructure and are recognized as the "holy grail" of distributed systems.

### 1.4 Organization of This Document

This document adopts a progressive organizational structure, guiding readers from theoretical foundations to practical applications and providing a comprehensive, in-depth examination of the Paxos algorithm family. We focus on **Basic Paxos**, explain its implementation details thoroughly, and cover the theoretical framework of the entire Paxos family.

First, **Chapter 2** establishes the theoretical foundations, introducing the formal definition of consensus, the FLP impossibility theorem, and fundamental system model assumptions. Next, **Chapters 3 and 4** examine the heart of Paxos, analyzing system roles and proposal mechanisms through mathematical models and explaining the two-phase protocol of Basic Paxos. After establishing an understanding of these mechanisms, **Chapter 5** turns to theoretical properties, rigorously proving algorithmic safety and exploring quantitative measures of liveness and fault tolerance.

We then turn to applications and extensions. **Chapter 6** explores concrete applications of Paxos in modern distributed systems. **Chapter 7** introduces the evolution of the Paxos family, including important variants such as Multi-Paxos, Fast Paxos, and EPaxos, and analyzes how they are optimized for different scenarios. Finally, **Chapter 8** summarizes the document and considers future directions in distributed consensus technology.

By studying this document, readers will develop a thorough understanding of distributed consensus, master the design principles and correctness-proof techniques of the Paxos family, and acquire the ability to apply these theories in practical systems. Readers are advised to possess basic knowledge of distributed systems and mathematical proofs before beginning, to combine theory with practice during study, and to consult the references at the end for further reading, thereby constructing a solid theoretical foundation in distributed systems.

---

## 2. Theoretical Foundations of the Paxos Algorithm Family

This chapter establishes a rigorous theoretical framework for Paxos. Beginning with the formal definition of consensus, we examine the theoretical limits of consensus in asynchronous network environments (the FLP impossibility theorem) and explain how Paxos finds a practical path within those limitations. This chapter also specifies the system model assumptions on which Paxos relies and systematically reviews the evolution and classification of the Paxos algorithm family.

### 2.1 Formal Definition of the Consensus Problem

In theoretical research on distributed systems, the **consensus problem** has a precise mathematical definition. Simply stated, the objective of a consensus algorithm is to enable a group of processes distributed across different nodes to agree on a value. To ensure algorithmic correctness and practicality, the research community [3,4,16,17] has defined three fundamental properties that consensus algorithms must satisfy simultaneously.

The first is **agreement**, the most fundamental safety guarantee of consensus algorithms. It requires all correct processes to agree on the same value: two distinct processes cannot decide different values. This property ensures that distributed systems do not experience data inconsistency through split-brain behavior when facing network partitions or node failures, thereby preserving system safety.

The second is **validity**, which constrains the origin of the decision value. If all correct processes propose the same value $v$, the value ultimately decided by any correct process must be $v$. This property excludes trivial solutions in which the algorithm always decides a fixed value (for example, always returning 0), ensuring that the algorithm has meaningful operation and exhibits nontriviality.

The third is **termination**, which concerns system liveness. This property requires all correct processes eventually to make a decision. The algorithm must not enter an infinite loop or wait indefinitely; it must produce a result within finite time.

**Mathematical formulation**:
Let $\Pi = \{p_1, p_2, \ldots, p_n\}$ be the set of processes, V the value domain, and each process $p_i$ have an initial value $v_i \in V$. Consensus algorithm A must satisfy:

- **Agreement**:
  $$\forall p_i, p_j \in \Pi \left(\text{correct}(p_i) \land \text{correct}(p_j) \land \text{decided}(p_i, x) \land \text{decided}(p_j, y)\right) \Rightarrow x = y$$

- **Validity**:
  $$\forall x \left(\text{decided}(p_i, x) \Rightarrow \exists p_j \in \Pi : \text{proposed}(p_j, x)\right)$$

- **Termination**:
  $$\forall p_i \in \Pi \left(\text{correct}(p_i) \Rightarrow \Diamond \text{decided}(p_i, x)\right)$$

> **Academic source**: This formal definition was first introduced by Fischer, Lynch, and Paterson in their classic paper "Impossibility of Distributed Consensus with One Faulty Process" (1985) [3] and was subsequently refined by Chandra and others.

### 2.2 Impossibility Results in Asynchronous Networks

Before examining Paxos in detail, it is necessary to understand the sword of Damocles hanging over all distributed consensus algorithms: the **FLP impossibility theorem** [3]. In 1985, Fischer, Lynch, and Paterson proved a discouraging result: in an asynchronous network model, even if only one process may fail, no deterministic consensus algorithm can simultaneously guarantee the agreement, validity, and termination properties described above.

This theorem reveals a fundamental tension in distributed system design. In a fully asynchronous environment, message delivery times are unbounded and process execution speeds are relative. Consequently, the system cannot distinguish a process that has completely crashed from one that is merely slow or experiencing delayed messages. Under such **failure uncertainty**, maintaining **safety** (agreement) may require the algorithm to wait indefinitely, sacrificing **liveness** (termination).

Faced with the limitations of the FLP theorem, Paxos takes a pragmatic approach: **always prioritize safety, and guarantee liveness only under specific conditions**.

Specifically, Paxos adopts a safety-first design philosophy. Regardless of network partitions, message delays, or node failures, Paxos guarantees that catastrophic data inconsistency will not occur. If network conditions are exceptionally poor, the algorithm may temporarily fail to reach consensus (sacrificing liveness), but it will never produce an incorrect result.

To address liveness, Paxos introduces failure detectors or relies on partial synchrony assumptions [4]. This means that as long as the system remains relatively stable for a sufficiently long period (for example, message delays remain within a certain bound), Paxos can eventually reach consensus. In engineering practice, randomized timeouts and exponential backoff mechanisms enable Paxos to terminate within finite time with very high probability. This firm choice of CP (consistency and partition tolerance) in the CAP theorem makes Paxos a cornerstone of strongly consistent systems.

### 2.3 Problem Model and Assumptions

To ensure the correct operation of Paxos, we must establish a precise system model for its operating environment.

Paxos operates in an **asynchronous message-passing** environment. In this model, processes communicate by sending messages over a network. The network is unreliable: messages may be lost, duplicated, reordered, or delayed for arbitrary durations. However, the model assumes that message contents remain intact, meaning that Byzantine failures involving message tampering do not occur.

For node failures, Paxos adopts the **crash-recovery model**. Processes may stop operating (crash) at any time and may restart and recover at some future point. To ensure continued operation, the system must satisfy the **majority quorum** assumption: in a system of $n$ processes, at most $f < n/2$ processes may fail simultaneously. In other words, as long as more than half ($f+1$) of the processes remain active and mutually connected, the system can operate normally.

Let the total number of system processes be $n = 2f + 1$. Paxos relies on the property of majority quorum sets $Q$: any two majority sets $Q_1, Q_2$ necessarily intersect, namely $|Q_1 \cap Q_2| \geq 1$. This simple mathematical property is crucial to ensuring system consistency.

Under this model, theoretical system availability can be quantified using the binomial distribution. Assuming that the failure probability of an individual node is $p$ and that failures are mutually independent, the probability of system availability is:

$$\text{System availability} = P(\text{Number of failed nodes} \leq f) = \sum_{i=0}^{f} \binom{n}{i} \times p^i \times (1-p)^{n-i}$$

Within this model, Paxos must address several difficult problems: multiple proposers may concurrently submit conflicting proposals (concurrency conflicts); some acceptors may crash midway through the protocol (partial failures); and network partitions may divide the cluster, introducing the so-called split-brain risk. Basic Paxos uses an ingenious two-phase protocol to establish deterministic consistency amid these uncertainties.

### 2.4 Classification and Evolution of the Paxos Algorithm Family

As distributed system application scenarios have continued to expand, Paxos has evolved into a large family of algorithms to accommodate differing performance requirements.

For **performance optimization**, the best-known variant is **Multi-Paxos** [5]. To address the performance bottleneck of Basic Paxos requiring two rounds of messages to reach consensus, it introduces a stable Leader role and reduces the commitment of consecutive proposals to one message round, substantially increasing throughput. **Fast Paxos** [13] goes further, attempting to reduce message latency under ideal conflict-free conditions.

For **concurrency optimization**, **Generalized Paxos** [12] allows independent operations to execute concurrently, avoiding unnecessary waiting caused by global total ordering. **EPaxos** (Egalitarian Paxos) [10] proposes a leaderless parallel consensus mechanism that resolves conflicts through dependency graphs and is particularly suitable for low-latency, geographically distributed deployments.

For **flexibility**, **Flexible Paxos** [11] re-examines the majority quorum assumption, observing that the quorums of the Prepare and Accept phases need not completely overlap, thereby providing theoretical support for constructing asymmetric quorum systems.

From the application perspective, **Basic Paxos** focuses on **single-value consensus** and is the starting point for understanding the algorithm. In engineering practice, however, both distributed database transaction logs and state machine command sequences require **repeated consensus**, which is where Multi-Paxos and its variants excel. Through **state machine replication** (SMR), these algorithms transform consensus theory into practical, highly available systems.

Reviewing the development of the Paxos family reveals a clear progression of **incremental optimization**. While preserving the core **safety** property of Paxos, all variants employ different **trade-offs** to find the optimal balance among latency, throughput, availability, and complexity for particular application scenarios.

---

## 3. Comparison and Performance Analysis of the Paxos Algorithm Family

This chapter examines in depth the technical characteristics, performance, and suitable application scenarios of the various members of the Paxos algorithm family. Starting with the two fundamental performance metrics of message rounds and message complexity, we compare mainstream algorithms such as Basic Paxos, Multi-Paxos, and Fast Paxos in detail, focusing on the practical significance of $O(n²)$ complexity in modern network environments. Finally, we provide a practical algorithm selection guide to help readers make optimal technical decisions across different business scenarios.

### 3.1 Analysis of Core Performance Metrics

When evaluating the performance of consensus algorithms, **message rounds** and **message complexity** are the two most important quantitative metrics.

The number of **message rounds** directly determines the **latency** of reaching consensus. It is defined as the minimum number of communication round trips required from initiating a proposal to reaching consensus. For example, the fast path of Fast Paxos requires only one message round (Client → Acceptor → Learner), implying extremely low latency, whereas Basic Paxos requires two message rounds (Prepare + Accept). Each additional round generally adds one network round-trip time (RTT). Fewer rounds not only reduce latency but also reduce the algorithm's vulnerability to network jitter.

**Message complexity** reflects the algorithm's **network load** and **scalability**. It denotes the total number of messages required to reach consensus once, typically expressed as a function of cluster size $n$. Linear complexity $O(n)$ means that message volume grows linearly with the number of nodes, making it suitable for large clusters. Quadratic complexity $O(n²)$ means that message volume grows with the square of the number of nodes, consuming substantial bandwidth when node counts are high. Understanding these two metrics is a prerequisite for analyzing performance differences among Paxos variants in depth.

### 3.2 Detailed Comparison of the Paxos Algorithm Family

#### 3.2.1 Basic Paxos: The Theoretical Cornerstone

As the ancestor of the entire family, **Basic Paxos** is designed for correctness rather than performance. It adopts the classic **two-phase protocol**, so each consensus instance requires **2 message rounds**. Its message complexity is linear, **$O(n)$**, and each phase requires responses from a majority. Although this design offers modest performance in latency (2 RTT) and throughput (single-proposal processing), its **safety** has been established through the most rigorous proofs. It is therefore most suitable for **instructional demonstrations** or **low-frequency, high-consistency** scenarios such as configuration updates and leader election.

#### 3.2.2 Multi-Paxos: The Industry Standard

**Multi-Paxos** is an optimized version of Basic Paxos intended for practical engineering applications. By introducing a stable **Leader** role, it successfully eliminates the overhead of the Prepare phase. Once the Leader is stable, consensus requires only **1 message round**, while message complexity remains **$O(n)$**. This optimization supports **pipelining** and **batching** of submissions, substantially increasing throughput. Consequently, Multi-Paxos (and its close relative Raft) has become the de facto standard for **log replication** and **state machine replication**, and is widely used in distributed databases and storage systems.

#### 3.2.3 Fast Paxos: Ultra-Low Latency

**Fast Paxos** aims to minimize latency. It allows clients to send proposals directly to Acceptors, thereby achieving consensus in **1 message round** under ideal **conflict-free** conditions. However, this aggressive optimization comes at a cost: it requires **larger quorums**, and when a conflict occurs, the recovery process incurs **$O(n²)$** message complexity. Fast Paxos is therefore comparable to a Formula One racing car: extremely fast but highly demanding in terms of road conditions (conflict rate). It is suitable for small clusters with **latency-sensitive** workloads and **low conflict rates**.

#### 3.2.4 Flexible Paxos: Resource Flexibility

**Flexible Paxos** breaks away from the traditional majority quorum restriction. It establishes that the quorums of the Prepare and Accept phases need only intersect; each phase does not individually require a majority. This **asymmetric quorum** design retains **2 message rounds** and **$O(n)$** complexity while providing the system with considerable flexibility. For example, smaller Accept quorums can be configured to improve write performance or accommodate **asymmetric network topologies** across data centers. This is particularly suitable for resource-constrained scenarios or complex network environments.

#### 3.2.5 EPaxos: Leaderless High Concurrency

**EPaxos** (Egalitarian Paxos) completely abandons the concept of a Leader, achieving full **decentralization**. It allows all nodes to submit proposals concurrently and resolves ordering conflicts through **dependency graphs**. In scenarios involving **concurrent processing** and **commutative commands**, it can achieve consensus in **1 message round** and extremely high throughput. Although message complexity degrades to **$O(n²)$** when handling complex dependencies, its low-latency advantages in **geographically distributed replication** (Geo-Replication) make it a strong contender for constructing globally distributed databases.

### 3.3 In-Depth Analysis: A Balanced Perspective on $O(n²)$ Complexity

The **$O(n²)$** complexity found in Fast Paxos and EPaxos is often regarded as detrimental to performance, but this view requires a balanced assessment in the modern context.

First, it is an inevitable cost of a **latency-first** strategy. Both types of algorithms trade an increased number of messages (broadcasting) for fewer communication rounds. In **modern data center networks** characterized by high bandwidth and low latency, the additional messaging overhead is generally acceptable, whereas the latency benefit of eliminating one RTT is substantial.

Second, this complexity is **conditional**. Fast Paxos exhibits $O(n²)$ complexity only during conflict recovery, while EPaxos degrades only when handling complex dependencies. In practical **small- to medium-sized clusters** (3-7 nodes), the absolute message count associated with $O(n²)$ (for example, approximately 25 messages for 5 nodes) remains entirely manageable. Thus, for systems pursuing the highest performance, $O(n²)$ is not categorically unacceptable, but rather a cost that must be weighed against its benefits.

### 3.4 Overview of Algorithm Performance Trade-Offs

| Algorithm          | Message Rounds | Message Complexity | Latency | Throughput | Suitable Cluster Size | Core Advantages |
| :----------------- | :------------ | :------------- | :------- | :----- | :------- | :----------------- |
| **Basic Paxos**    | 2 rounds | $O(n)$ | Moderate | Low | Any | Theoretical simplicity, strong safety |
| **Multi-Paxos**    | 1 round (stable) | $O(n)$ | Low | High | Large | Industry standard, high throughput |
| **Fast Paxos**     | 1 round (conflict-free) | $O(n²)$ (conflicts) | Extremely low | Moderate | Small | Ultra-low latency |
| **Flexible Paxos** | 2 rounds | $O(n)$ | Moderate | High | Medium to large | Flexible configuration, adaptation to heterogeneous environments |
| **EPaxos**         | 1 round (concurrent) | $O(n²)$ (dependencies) | Low | Extremely high | Medium | Leaderless concurrency, geographic distribution |

### 3.5 Selection Guide: How to Choose the Appropriate Paxos Variant

When selecting among numerous Paxos variants, technical decisions should follow a scenario-driven approach.

If your business is **extremely latency-sensitive** (for example, high-frequency trading or real-time competitive gaming) and the cluster is relatively small (<10 nodes), **Fast Paxos** or **EPaxos** is the preferred choice. The former suits environments with few conflicts, while the latter suits highly concurrent scenarios.

If you need to construct a general-purpose **high-throughput** system (such as distributed database logging or storage replication) and require a mature, stable solution, **Multi-Paxos** (or Raft) is the undisputed industry standard. It achieves an optimal balance between performance and scalability.

If your system operates in **resource-constrained** environments (such as IoT) or environments with **complex network topologies** (such as intercontinental data centers), **Flexible Paxos** provides the necessary flexibility, allowing you to adjust quorum configurations according to actual conditions to optimize performance.

Finally, if your requirements are limited to **low-frequency metadata management** or configuration synchronization and you prefer a simple implementation, the fundamental **Basic Paxos** is often the safest choice.

---

## 4. Mathematical Model of the Paxos Algorithm: Basic Paxos as an Example

As the theoretical cornerstone of the entire Paxos algorithm family, Basic Paxos provides a rigorous mathematical model that establishes a solid conceptual framework for distributed consensus [1,2]. Although subsequent variants such as Multi-Paxos and Fast Paxos have emerged to optimize specific scenarios, they all inherit the safety guarantees and core protocol structure of Basic Paxos [5,12,13]. This chapter examines the mathematical model of Basic Paxos in depth, progressing from the logical abstraction of roles to the formal definition of proposals, and then to the safety invariants and liveness conditions that ensure algorithmic correctness. This establishes the theoretical foundation needed for a comprehensive understanding of how the Paxos algorithm family operates [1,2,16].

### 4.1 Role Definitions and Responsibilities

In the logical abstraction of Basic Paxos, system nodes are divided into three core roles, each with distinct responsibilities and specific behavioral rules. It is important to note that, in practical engineering implementations, a physical node often performs multiple roles simultaneously to improve resource utilization.

The **Proposer** initiates the consensus process, proposes candidate values, and advances the decision-making workflow. Its core behavioral rules include generating globally unique, monotonically increasing proposal numbers and strictly executing the two-phase protocol (Prepare and Accept). The Proposer must be capable of processing feedback and dynamically deciding, based on Acceptor responses, whether to continue advancing the current proposal or initiate consensus again upon encountering a competing proposal with a higher number. This feedback-based adaptive mechanism is key to resolving livelock problems.

The **Acceptor** constitutes the "jury" of consensus decision-making. Its principal responsibilities are to participate in voting and maintain the algorithm's safety state. To ensure consistent decisions, the Acceptor must persistently store three critical state variables: the highest promised proposal number `promised_n (used to reject old proposals), the accepted proposal number `accepted_n, and its corresponding proposal value `accepted_value. Acceptor behavior is strictly constrained: for a Prepare request, it updates its promise only when the proposal number exceeds the promised number; for an Accept request, it must accept the proposal provided that doing so does not violate an existing promise. This "promise-accept" mechanism effectively prevents old proposals from interfering with a new consensus round.

The **Learner** is a passive recipient of the consensus outcome, responsible for learning and applying the value on which agreement has ultimately been reached. The Learner does not directly participate in decision-making; instead, it observes the consensus state by listening for acceptance messages from Acceptors. When it detects that a particular value has been accepted by more than half (a majority) of the Acceptors, it confirms that value as the final decision and learns it. This design decouples decision-making logic from application logic, enabling greater flexibility in system expansion.

### 4.2 Formal Representation of Proposals

To derive the algorithm rigorously using mathematics, we must formally define the core concept of a "proposal."

**Definition 4.1** (Proposal): A proposal is defined as a two-tuple `(n, v). Here, $n \in \mathbb{N}$ denotes the proposal number, which must satisfy global uniqueness and monotonic increase and is typically generated by combining a timestamp with a node ID; $v \in V$ denotes the proposal value, belonging to the set $V$ of all possible values.

**Definition 4.2** (Proposal Ordering): The partial ordering relation among proposals depends entirely on the magnitudes of their numbers. For any two proposals $(n_1, v_1)$ and $(n_2, v_2)$, we define $(n_1, v_1) < (n_2, v_2)$ if and only if $n_1 < n_2$. This ordering mechanism provides an explicit priority criterion for resolving concurrency conflicts, ensuring deterministic algorithmic behavior when multiple Proposers compete.

### 4.3 Safety Invariants

Paxos is widely recognized as the "gold standard" of distributed consensus because of its comprehensive safety proofs. The correctness of the algorithm depends on the following progressively stronger mathematical invariants:

**Invariant P1** (Non-Violation of Promises) guarantees the monotonicity of an individual Acceptor's behavior. It states that if an Acceptor $a$ has promised a proposal numbered $n$, it will never subsequently accept any proposal numbered below $n$. Its formal expression is:
$$\forall \text{acceptor } a, \forall n \in \mathbb{N}: \text{Promise}(a, n) \Rightarrow \neg\text{Accept}(a, (n', v')) \text{ for any } n' < n$$

**Invariant P2** (Agreement) is the ultimate objective of the algorithm, requiring all chosen proposals to have the same value. This means that regardless of how many rounds of consensus the system undergoes, once a decision is reached, the result is unique:
$$\forall \text{proposals } p_1 = (n_1, v_1), p_2 = (n_2, v_2): \left(\text{chosen}(p_1) \land \text{chosen}(p_2)\right) \Rightarrow v_1 = v_2$$

To prove P2, we must introduce a stronger constraint. **Invariant P2a** (Acceptance Agreement) states that if proposal $p_1$ is chosen, then any proposal $p_2$ with a higher number that is accepted by an Acceptor must have the same value as $p_1$:
$$\forall \text{proposals } p_1 = (n_1, v_1), p_2 = (n_2, v_2): \left(\text{chosen}(p_1) \land n_2 > n_1 \land \text{accepted}(p_2)\right) \Rightarrow v_2 = v_1$$

Furthermore, **Invariant P2b** (Proposal Agreement) moves the constraint earlier, to the Proposer stage, requiring that if proposal $p_1$ is chosen, then any proposal $p_2$ with a higher number that is issued by a Proposer must also have the same value as $p_1$:
$$\forall \text{proposals } p_1 = (n_1, v_1), p_2 = (n_2, v_2): \left(\text{chosen}(p_1) \land n_2 > n_1 \land \text{proposed}(p_2)\right) \Rightarrow v_2 = v_1$$

The resulting **Invariant P2c** (Core Invariant) specifies the concrete rules by which a Proposer selects a proposal value. This is the central foundation of the Paxos algorithm design:
$$\forall \text{proposal } p = (n, v): \text{proposed}(p) \Rightarrow$$
$$\exists S \subseteq \text{Acceptors}, |S| > |\text{Acceptors}|/2:$$
$$\left(\forall a \in S: \neg\exists p' = (n', v'), n' < n, \text{accepted}(a, p')\right) \lor$$
$$\left(\forall a \in S: \max\{n' | \text{accepted}(a, (n', v')), n' < n\} \text{ corresponds to the value } v\right)$$
In simple terms, P2c requires the Proposer to demonstrate, before issuing a proposal, that its value will not violate consensus already reached.

### 4.4 Liveness Conditions

Although safety guarantees that the algorithm does not produce incorrect results, liveness conditions are also needed to ensure that the algorithm produces a result, thereby satisfying termination.

**Condition L1** (Eventual Leader) addresses livelock. Because multiple Proposers continually preempting one another's proposal numbers may prevent consensus from being reached, there must exist a time $t$ after which only one Proposer $p$ remains active (Leader Election):
$$\exists \text{proposer } p, \exists \text{time } t: \forall t' \geq t: \text{p is the only active proposer}$$

**Condition L2** (Network Stability) establishes fundamental requirements for the underlying network environment. Although Paxos tolerates message loss and reordering, reaching consensus requires a time $t$ and a majority set $M$ such that communication among nodes in that set is reliable, allowing the two-phase protocol to complete successfully:
$$\exists \text{time } t, \exists \text{majority set } M: \forall t' \geq t: \text{communication among nodes in M is reliable}$$

Together, these mathematical properties constitute the theoretical guarantees of correctness and eventual consistency for Basic Paxos in asynchronous network environments.

---

## 5. Detailed Explanation of the Paxos Two-Phase Protocol: Basic Paxos Implementation

Basic Paxos employs a classic two-phase commit (Two-Phase Commit) protocol to ensure the safety of distributed consensus. This design ingeniously separates "promising" from "accepting" to address complex problems such as conflicts between concurrent proposals and network anomalies. The protocol was first proposed by Lamport in "The Part-Time Parliament." By introducing a majority voting mechanism, it ensures that the system can still reach agreement when some nodes fail [1,2].

### 5.1 Phase One: Prepare Phase

The central objectives of the first phase are **obtaining promises** and **discovering history**. Through this phase, the Proposer must establish priority for its proposal number and determine whether a potentially agreed-upon value already exists in the system, thereby ensuring the consistency of subsequent proposals.

```text
    Proposer                              Acceptor A        Acceptor B        Acceptor C
        |                                     |                 |                 |
        |                                     |                 |                 |
   ┌────────┐                                 |                 |                 |
   │Gen. no. │                                 |                 |                 |
   │ n=5    │                                 |                 |                 |
   └────────┘                                 |                 |                 |
        |                                     |                 |                 |
        |─ Prepare(5) ───────────────────────>|                 |                 |
        |                                     |                 |                 |
        |─ Prepare(5) ─────────────────────────────────────────>|                 |
        |                                     |                 |                 |
        |─ Prepare(5) ───────────────────────────────────────────────────────────>|
        |                                     |                 |                 |
        |                               ┌─────────┐       ┌─────────┐       ┌─────────┐
        |                               │Check:   │       │Check:   │       │Check:   │
        |                               │5>minProp│       │5>minProp│       │5>minProp│
        |                               │Update:  │       │Update:  │       │Update:  │
        |                               │minProp=5│       │minProp=5│       │minProp=5│
        |                               └─────────┘       └─────────┘       └─────────┘
        |                                    |                 |                 |
        |<─ Promise(5,null) ─────────────────|                 |                 |
        |                                    |                 |                 |
        |<─ Promise(5,[3,"value1"]) ───────────────────────────|                 |
        |                                    |                 |                 |
        |<─ Promise(5,null) ─────────────────────────────────────────────────────|
        |                                    |                 |                 |
   ┌────────────┐                            |                 |                 |
   │Got quorum  │                            |                 |                 |
   │responses;  │                            |                 |                 |
   │highest val.│                            |                 |                 |
   │(5,"value1")│                            |                 |                 |
   └────────────┘                            |                 |                 |
        |                                    |                 |                 |
```

The diagram above illustrates the interaction workflow of the Prepare phase. The Proposer generates the number $n=5$ and broadcasts a Prepare request. Upon receiving the request, an Acceptor checks whether $n$ exceeds its minimum promised number `minProp. If this condition is satisfied, the Acceptor updates `minProp to 5 and promises not to accept proposals numbered below 5. More importantly, if an Acceptor has previously accepted a proposal (for example, Acceptor B previously accepted "value1" with proposal number 3), it must return that proposal's number and value to the Proposer. After receiving Promise responses from a majority (3 nodes in this example), the Proposer must execute strict **value selection logic**: check whether the responses contain previously accepted proposal values. If they do, the Proposer must select the value associated with the highest proposal number (namely, "value1") as its own proposal value, thereby carrying forward the existing consensus. Only when all responses are empty may the Proposer freely propose its own value.

#### 5.1.1 Proposer Algorithm Logic

The Proposer's behavior drives the entire protocol. It must first generate a globally unique proposal number, typically by combining a timestamp with a node ID. Subsequently, the Proposer broadcasts a Prepare request and waits for majority responses. If insufficient responses arrive within the timeout period, or if a NACK rejection message is received (indicating the existence of a higher-numbered proposal), the Proposer must increment its proposal number and retry. Once majority Promise responses are obtained, the Proposer must examine all responses to identify the proposal value with the largest `accepted_n. If such a value is found, it must be used in the second phase; otherwise, the initial proposed value may be used.

**Algorithm 5.1**: **Proposer_Prepare_Phase(v)**
**Input**: v - Proposal value
**Output**: boolean - Whether the second phase can begin

```pseudocode
 1:  n ← generate_unique_proposal_number()     // Generate a unique proposal number
 2:  responses ← ∅                             // Initialize the response set
 3:  broadcast Prepare(n) to all acceptors     // Broadcast to all acceptors
 4:  while |responses| < majority_size do      // Wait for majority responses
 5:      response ← wait_for_response(timeout)
 6:      if response = timeout then
 7:          return false                      // Timeout; restart
 8:      else if response.type = Promise then
 9:          responses ← responses ∪ {response}
10:      else if response.type = NACK then
11:          n ← max(n, response.promised_n) + 1  // Adjust the proposal number
12:          goto 3                            // Resend Prepare
13:      end if
14:  end while
15:
16:  // Value selection: select the appropriate value from Promise responses
17:  max_accepted_n ← -1
18:  chosen_value ← v                          // Use the original proposal value by default
19:  for each response in responses do
20:      if response.accepted_n ≠ null and response.accepted_n > max_accepted_n then
21:          max_accepted_n ← response.accepted_n
22:          chosen_value ← response.accepted_value  // Select the highest-numbered accepted value
23:      end if
24:  end for
25:
26:  return (true, chosen_value)               // Return success indicator and selected value
```

#### 5.1.2 Acceptor State Transitions

The Acceptor is the guardian of the protocol and is responsible for maintaining the system's safety state. Each Acceptor must persist three critical variables: `promised_n records the lower bound of promised proposal numbers to prevent interference from old proposals; `accepted_n and `accepted_value record the highest-numbered accepted proposal and communicate historical consensus information to the Proposer. When processing a Prepare request, the Acceptor updates its promise and returns a Promise only if $n > \text{promised\_n}$; otherwise, it returns a NACK, informing the Proposer of the current promise threshold so that it can quickly catch up.

**Algorithm 5.2**: **Acceptor_Handle_Prepare(n)**
**Input**: n - Proposal number
**Output**: Promise response or ignore

```pseudocode
 1:  if n > promised_n then
 2:      promised_n ← n                        // Update the highest promised number
 3:      if accepted_n ≠ null then
 4:          return Promise(n, accepted_n, accepted_value)
 5:      else
 6:          return Promise(n, null, null)     // No proposal accepted yet
 7:      end if
 8:  else
 9:      return NACK(promised_n)               // Return current promised number so the Proposer can adjust
10:  end if
```

#### 5.1.3 Theoretical Analysis

**Theorem 5.1** (Safety of the Prepare Phase) states that if the Proposer successfully receives Promise responses from a majority during the Prepare phase, the system can no longer approve any proposal with a number below $n$. This is because a majority of nodes have already promised not to accept requests numbered below $n$. According to the majority principle of Paxos, any proposal seeking consensus must obtain majority support. Since a majority has already promised $n$, a proposal numbered below $n$ cannot gather enough votes and is effectively blocked. This mechanism ensures the monotonic increase of proposal numbers and is an important safeguard against rewriting history in Paxos.

### 5.2 Phase Two: Accept Phase

The objectives of the second phase are to **submit the proposal** and **reach consensus**. In this phase, the Proposer broadcasts the value determined in the first phase to the Acceptors and requests that they formally accept the proposal.

```text
    Proposer                              Acceptor A        Acceptor B        Acceptor C                Learner D
        |                                     |                 |                 |                         |
        |                                     |                 |                 |                         |
   ┌────────────┐                             |                 |                 |                         |
   │From phase 1│                             |                 |                 |                         |
   │select value│                             |                 |                 |                         |
   │(5,"value1")│                             |                 |                 |                         |
   └────────────┘                             |                 |                 |                         |
        |                                     |                 |                 |                         |
        |─ Accept(5,"value1") ───────────────>|                 |                 |                         |
        |                                     |                 |                 |                         |
        |─ Accept(5,"value1") ─────────────────────────────────>|                 |                         |
        |                                     |                 |                 |                         |
        |─ Accept(5,"value1") ───────────────────────────────────────────────────>|                         |
        |                                     |                 |                 |                         |
        |                               ┌─────────┐       ┌─────────┐       ┌─────────┐                     |
        |                               │Check:   │       │Check:   │       │Check:   │                     |
        |                               │5≥minProp│       │5≥minProp│       │5≥minProp│                     |
        |                               │Accept   │       │Accept   │       │Accept   │                     |
        |                               │Update   │       │Update   │       │Update   │                     |
        |                               └─────────┘       └─────────┘       └─────────┘                     |
        |                                     |                 |                 |                         |
        |<─ Accepted(5,"value1") ─────────────|                 |                 |                         |
        |                                     |                 |                 |                         |
        |<─ Accepted(5,"value1") ───────────── ─────────────────|                 |                         |
        |                                     |                 |                 |                         |
        |<─ Accepted(5,"value1") ─────────────────────────────────────────────────|                         |
        |                                     |                 |                 |                         |
   ┌────────────┐                             |                 |                 |                         |
   │Got quorum  │                             |                 |                 |                         |
   │confirmed   │                             |                 |                 |                        |
   │Chosen      │                             |                 |                 |                         |
   └────────────┘                             |                 |                 |                         |
        |                                     |                 |                 |                         |
        |                                     |─ Accepted(5,"value1") ─────────────────────────────────────>|
        |                                     |                 |                 |                         |
        |                                     |                 |─ Accepted(5,"value1") ───────────────────>|
        |                                     |                 |                 |                         |
        |                                     |                 |                 |─ Accepted(5,"value1") ─>|
        |                                     |                 |                 |                         |
        |                                     |                 |                 |                  ┌─────────────┐
        |                                     |                 |                 |                  │Get Accepted │
        |                                     |                 |                 |                  │messages;    │
        |                                     |                 |                 |                  │check quorum │
        |                                     |                 |                 |                  │learn value  │
        |                                     |                 |                 |                  └─────────────┘
```

The Accept phase follows a straightforward workflow. The Proposer sends Accept requests containing the value "value1" determined in the first phase and proposal number 5. Upon receiving a request, an Acceptor again checks whether the number is no less than its current promised number `minProp. If the check succeeds, the Acceptor formally accepts the proposal, updates its local `acceptedProp and `acceptedValue, and broadcasts Accepted messages to the Learner and Proposer. Once the Learner receives Accepted messages from a majority, it can confirm that the value has been chosen (Chosen). In this example, all three Acceptors accept the proposal, their states are updated in synchronization, and the Learner ultimately confirms that consensus has been reached.

#### 5.2.1 Proposal Value Selection Algorithm

Proposal value selection is the most ingenious and also the most easily misunderstood part of Paxos. It directly determines whether the algorithm can maintain consistency in complex concurrent environments. The central idea is that **the Proposer cannot propose values arbitrarily; it must respect the possibility that agreement has already begun to form historically.** Specifically, the Proposer must inspect all Promise responses. If the response set contains non-null `accepted_value entries, the Proposer must select the value associated with the highest-numbered proposal as the value of the current proposal. This is equivalent to the Proposer taking over the previous proposal, ensuring that even if the previous Proposer fails, a value on which partial consensus has already been reached can be inherited and ultimately established by its successor. Only when all responses are empty (that is, no Acceptor has accepted any proposal) may the Proposer introduce its own new value.

**Algorithm 5.3**: **Select_Proposal_Value(R)**
**Input**: R - Set of Promise responses {$(n_1, v_1), (n_2, v_2), \ldots, (n_k, v_k)$}
**Output**: v - Final proposal value

```pseudocode
 1:  R' ← {(ni, vi) ∈ R | vi ≠ null}        // Filter non-null responses
 2:  if R' = ∅ then
 3:      v ← initial_proposal_value           // Use the initial proposal value
 4:  else
 5:      max_n ← max{nj | (nj, vj) ∈ R'}      // Find the highest number
 6:      v ← value where (max_n, v) ∈ R'      // Select the value corresponding to the highest number
 7:  end if
 8:  return v
```

#### 5.2.2 Execution of the Accept Phase

After entering the Accept phase, the Proposer broadcasts Accept requests to all Acceptors. As in the Prepare phase, it must wait for Accepted responses from a majority. If it receives a NACK (indicating intervention by a higher-numbered Proposer), the current round fails, and it must return to the Prepare phase to compete again. If it successfully obtains majority responses, the Proposer can additionally broadcast a Chosen message to notify Learners, although Learners can generally also discover the result directly by listening to Acceptor messages.

**Algorithm 5.4**: **Proposer_Accept_Phase(n, v)**
**Input**: n - Proposal number, v - Proposal value
**Output**: boolean - Whether consensus has been reached

```pseudocode
 1:  accepted_responses ← ∅                    // Initialize the accepted response set
 2:  broadcast Accept(n, v) to all acceptors   // Broadcast to all acceptors
 3:  while |accepted_responses| < majority_size do
 4:      response ← wait_for_response(timeout)
 5:      if response = timeout then
 6:          return false                      // Timeout; restart
 7:      else if response.type = Accepted then
 8:          accepted_responses ← accepted_responses ∪ {response}
 9:      else if response.type = NACK then
10:          return false                      // Rejected; restart the Prepare phase
11:      end if
12:  end while
13:
14:  // Notify all Learners that consensus has been reached
15:  broadcast Chosen(n, v) to all learners
16:  return true                              // Consensus reached
```

For the Acceptor, the logic for handling Accept requests is relatively simple. It need only verify that the request number $n$ is no less than its promised `promised_n. Note that the $\ge$ symbol is used here to allow retry requests for the same Proposal to succeed. If validation succeeds, the Acceptor updates its state and returns an Accepted message; otherwise, it returns a NACK.

**Algorithm 5.5**: **Acceptor_Handle_Accept(n, v)**
**Input**: n - Proposal number, v - Proposal value
**Output**: Accepted response or ignore

```pseudocode
 1:  if n ≥ promised_n then                   // Use ≥ so repeated requests with the same number can also be accepted
 2:      accepted_n ← n                        // Record accepted proposal number
 3:      accepted_value ← v                    // Record accepted proposal value
 4:      return Accepted(n)                    // Return acceptance response
 5:  else
 6:      return NACK(promised_n)               // Return current promised number so the Proposer can adjust
 7:  end if
```

#### 5.2.3 Correctness Proof

**Theorem 5.2** (Safety of Basic Paxos) is the cornerstone of the entire algorithm and guarantees **agreement**: if proposal $(n_1, v_1)$ is chosen, all higher-numbered chosen proposals $(n_2, v_2)$ must satisfy $v_1 = v_2$.

We can understand this property through proof by contradiction or mathematical induction. Suppose $(n_1, v_1)$ has already been chosen, meaning that a majority set $S_1$ has accepted it. For any subsequent proposal $(n_2, v_2)$ (where $n_2 > n_1$), the Proposer must obtain promises from a majority $S_2$ during the Prepare phase. By the majority property, $S_1$ and $S_2$ necessarily intersect; let $a$ be a node in their intersection. Because $a$ has already accepted $(n_1, v_1)$, it must report this fact when responding to Prepare($n_2$), unless it has subsequently accepted another proposal numbered between $n_1$ and $n_2$, a case that can be proved recursively through mathematical induction. According to the selection logic of Algorithm 5.3, the Proposer must select $v_1$ as the value of $v_2$. Consequently, all subsequent decisions will be fixed on $v_1$, thereby ensuring global agreement.

### 5.3 Learner Learning Mechanism

The Learner's role is relatively passive: it does not participate directly in decision-making but is responsible for discovering the consensus result. Its learning mechanism is generally based on **monitoring majority responses**: it continuously listens for Accepted messages from Acceptors. The Learner maintains a local counter recording the number of Accepted messages received for each proposal number $n$ and value $v$. Once the count for a two-tuple $(n, v)$ reaches the majority threshold ($\lfloor |Acceptors|/2 \rfloor + 1$), the Learner confirms that the value has been chosen and outputs it or applies it to the state machine.

**Algorithm 5.6**: **Learner_Learning_Algorithm()**
**Input**: Stream of Accepted messages
**Output**: Learned consensus value

```pseudocode
 1:  count ← empty_map()                       // Initialize the counter map
 2:  majority_size ← ⌊|Acceptors|/2⌋ + 1       // Calculate majority size
 3:  while true do
 4:      message ← wait_for_accepted_message()
 5:      if message.type = Accepted(n, v) then
 6:          count[n][v] ← count[n][v] + 1      // Increment count
 7:          if count[n][v] ≥ majority_size then
 8:              output "Value v has been chosen"           // Output the consensus result
 9:              learned_values ← learned_values ∪ {v}
10:          end if
11:      end if
12:  end while
```

### 5.4 Algorithm Complexity Analysis

Analyzing the performance of Basic Paxos helps us understand its bottlenecks in practical applications.

In terms of **time complexity**, under ideal conditions (without contention or failures), Basic Paxos requires 2 network round trips (Prepare + Accept) to reach consensus. In the worst case, however, if multiple Proposers alternately initiate higher-numbered proposals (livelock), the algorithm may become trapped in an infinite Prepare-NACK cycle and fail to terminate. This is why practical applications generally use randomized backoff or Leader election to break livelock.

In terms of **message complexity**, Basic Paxos requires $O(n^2)$ messages per consensus round ($n$ Proposers broadcasting to $n$ Acceptors). This is a substantial performance overhead. Consequently, industry widely adopts the **Multi-Paxos** optimization: by electing a stable Leader, subsequent consensus instances can skip the Prepare phase and execute only the Accept phase, thereby reducing message complexity to $O(n)$ and substantially reducing latency.

In terms of **space complexity**, the Acceptor must persist its state, with space complexity $O(1)$ (only the latest number and value need to be stored). The Learner must cache received Accepted messages to determine whether a majority has been reached. Its space complexity depends on the number of concurrent proposals and is typically $O(k)$.

---

## 6. Analysis of the Theoretical Properties of Paxos

This chapter examines the theoretical foundations of Paxos in depth. We prove its safety from a rigorous mathematical perspective, meaning that the algorithm never produces an incorrect result; analyze its liveness and explore the conditions for reaching consensus in asynchronous network environments; and quantify its fault tolerance and performance complexity. These theoretical analyses not only establish algorithmic correctness but also guide parameter tuning and architectural design in practical engineering implementations.

### 6.1 Mathematical Proof of Safety

Safety is the most important property of Basic Paxos, and we verify its correctness through rigorous mathematical proofs [1,2]. Safety primarily comprises two aspects: **uniqueness** and **validity**.

#### 6.1.1 Fundamental Safety Theorem

**Theorem 6.1** (Uniqueness Theorem): In any execution, if two proposals $(n, v)$ and $(n', v')$ are chosen, then necessarily $v = v'$. That is, at most one value can be chosen in the system.

> **Academic source**: This theorem and its proof techniques were originally introduced by Leslie Lamport in his classic papers "The Part-Time Parliament" (1998) and "Paxos Made Simple" (2001) [1,2]. The proof techniques are based on the combinatorial properties of majority intersections and analysis of algorithmic invariants [16].

**Proof**:
We use proof by contradiction to establish this crucial property.

**Assumption**: Suppose two distinct values $v_1 \neq v_2$ are both chosen. Let proposals $(n_1, v_1)$ and $(n_2, v_2)$ be chosen respectively and, without loss of generality, assume $n_1 < n_2$. This means that proposal $(n_1, v_1)$ is chosen first, followed by proposal $(n_2, v_2)$.

**1. Majority Intersection Property**
Because $(n_1, v_1)$ is chosen, by the definition of being chosen, there exists a majority set of Acceptors $S_1$ that accepted this proposal. Similarly, for $(n_2, v_2)$, there exists a majority set $S_2$. By the definition of a majority ($|S| > N/2$), any two majority sets necessarily intersect, namely $S_1 \cap S_2 \neq \emptyset$.

**2. Derivation of the Contradiction**
Let Acceptor $a \in S_1 \cap S_2$ be a member of the intersection.

- Because $a \in S_1$, it accepted $(n_1, v_1)$.
- Because $a \in S_2$, it also participated in the decision process for $(n_2, v_2)$.

According to the rules of the Prepare phase of Paxos, before issuing Accept$(n_2, v_2)$, the Proposer must obtain majority promises in response to Prepare$(n_2)$. When Acceptor $a$ receives the Prepare$(n_2)$ request, because $n_2 > n_1$ and $a$ has already accepted $(n_1, v_1)$, the protocol requires $a$ to report its highest-numbered accepted proposal $(n_1, v_1)$ in the Promise response.

**3. Proposal Value Selection Constraint**
According to the **proposal value selection logic** of Algorithm 5.3, after receiving the set of Promise responses, the Proposer must select the value of the highest-numbered accepted proposal among all responses as its own proposal value. Because $a$ reported $(n_1, v_1)$, when constructing proposal $(n_2, v_2)$, the accepted proposals observed by the Proposer necessarily include $(n_1, v_1)$ (or a higher-numbered proposal whose value must also equal $v_1$). Therefore, the Proposer is compelled to set $v_2 = v_1$.

**Conclusion**:
This contradicts our assumption that $v_1 \neq v_2$. Therefore, the assumption is false, and uniqueness is proved. This proof reveals the core mechanism of Paxos: **majority intersection ensures information propagation, while inheritance of proposal values ensures continuity of consensus**.

#### 6.1.2 Validity Theorem

**Theorem 6.2** (Validity Theorem): Only a value proposed by some Proposer can be chosen.

**Proof**:
We can prove this by mathematical induction on proposal numbers.

1. **Base case**: For the proposal with the smallest number $n_0$ in the system, the Promise responses returned by all Acceptors during the Prepare phase necessarily contain no accepted proposals (because there are no proposals numbered below $n_0$). Therefore, the Proposer may freely select its initial value $v_0$. This value is clearly proposed by the Proposer.
2. **Inductive step**: Assume that for all chosen proposals numbered $n < k$, their values originate from a proposal made by some Proposer. For proposal number $k$, the Promise responses collected by the Proposer during the Prepare phase are either empty (in which case it selects its own value) or contain a series of accepted proposals $(n_i, v_i)$, where $n_i < k$. According to the algorithmic logic, the Proposer selects $v_{max}$ associated with the highest proposal number as the value of its current proposal. By the inductive hypothesis, $v_{max}$ also originates from a proposal made by some Proposer.
3. **Conclusion**: Ultimately, every chosen value originates from an initial proposal made by some Proposer; the algorithm does not generate new values out of nothing.

### 6.2 Liveness Analysis

Liveness analysis is a central theoretical difficulty in analyzing Paxos because it is directly related to the limitations established by the FLP impossibility theorem.

#### 6.2.1 The FLP Theorem and Paxos Trade-Offs

The **FLP impossibility theorem** states that in an asynchronous distributed system, even if only one process may fail, no deterministic consensus algorithm can guarantee both **safety** and **liveness** simultaneously [3].

Faced with this theoretical limitation, Paxos adopts a **safety-first** strategy:

- **Preserve safety**: Under any network delay, partition, or node failure (non-Byzantine), the algorithm never violates agreement.
- **Compromise on liveness**: The algorithm does not guarantee consensus within finite time under all circumstances. In particular, when multiple Proposers continually compete (livelock), the system may stall.

However, this does not mean that Paxos is unusable in practice. By introducing a **partial synchrony** assumption, meaning that the system is assumed eventually to enter a relatively stable state, Paxos can satisfy **conditional liveness**.

#### 6.2.2 Liveness Conditions and Theoretical Guarantees

**Theorem 6.3** (Conditional Liveness Theorem): If the following conditions are satisfied, Basic Paxos guarantees eventual termination (consensus):

1. **Eventual Leader**: There exists a time $T$ such that after $t > T$, exactly one Proposer is active in the system.
2. **Network stability**: There exist a time $T$ and a majority set $M$ such that after $t > T$, communication among nodes within $M$ is reliable and delays are bounded.
3. **Failure detection**: The system is equipped with an eventually strong failure detector (Eventually Strong Failure Detector, $\diamond S$), capable of eventually identifying failed nodes accurately.

**Proof sketch**:
Once the system enters a stable state, the sole Proposer can complete the Prepare phase without interference (satisfying network stability). Because there are no competitors, it can also complete the Accept phase successfully (satisfying leader uniqueness). As long as a majority of nodes remain operational, the consensus process can progress.

#### 6.2.3 Livelock and Engineering Solutions

**Livelock phenomenon**:
In a purely asynchronous environment, if two or more Proposers alternately initiate proposals and each manages to preempt the Prepare phase before the other completes the Accept phase, the system becomes trapped in an infinite loop.

```text
Timeline illustration (contention causes livelock):
Proposer A: Prepare(n)   -> OK
Proposer B:              Prepare(n+1) -> OK (A is preempted)
Proposer A:                          Prepare(n+2) -> OK (B is preempted)
Proposer B:                                      Prepare(n+3) -> OK ...
Result:     None chosen  None chosen None chosen
```

**Engineering solutions**:

1. **Randomized Backoff**:
   When a Proposer discovers that its proposal has been rejected, it waits for a random interval instead of retrying immediately. This breaks the synchronization of contention, allowing one Proposer an opportunity to complete consensus before the others resume.

   ```python
   def propose_with_backoff(self, value):
       backoff = random.uniform(0.1, 0.5)  # Initial randomized backoff
       while not self.consensus_reached:
           try:
               self.basic_paxos_propose(value)
           except ProposalRejected:
               time.sleep(backoff)
               # Exponential backoff to avoid congestion
               backoff = min(backoff * 2, MAX_BACKOFF)
   ```

2. **Leader Election**:
   This is the most comprehensive solution (as adopted by Multi-Paxos and Raft). An election mechanism selects a unique Leader, which handles all write requests centrally. As long as the Leader remains stable, contention does not occur.

### 6.3 Quantitative Analysis of Fault Tolerance

#### 6.3.1 Crash Fault-Tolerance Bounds (Non-Byzantine)

**Theorem 6.4** (Upper Bound on Fault Tolerance): For a system of $N$ nodes, Basic Paxos can tolerate at most $f = \lfloor (N-1)/2 \rfloor$ node **crash failures**.

**Note**: This bound applies to non-Byzantine environments, where nodes may stop responding but do not send malicious or fabricated messages.

**Derivation**:
To ensure agreement, any two majority sets must intersect. Let the majority size be $Q$.

- Intersection condition: $2Q > N \Rightarrow Q \ge \lfloor N/2 \rfloor + 1$
- Availability condition: For the system to continue operating after $f$ node failures, the remaining nodes must be sufficient to form at least one majority, namely $N - f \ge Q$.

Combining the two expressions: $N - f \ge \lfloor N/2 \rfloor + 1 \Rightarrow f \le N - (\lfloor N/2 \rfloor + 1) = \lceil N/2 \rceil - 1 = \lfloor (N-1)/2 \rfloor$.

**Typical configurations**:

- **3 nodes**: Tolerates 1 failure.
- **5 nodes**: Tolerates 2 failures.
- **7 nodes**: Tolerates 3 failures.

#### 6.3.2 Network Partition Tolerance

**Theorem 6.5** (Partition Tolerance): When a network partition occurs, Basic Paxos maintains safety but may temporarily lose liveness.

**Analysis**:

- **Safety**: If a partition divides the system into several mutually disconnected subnetworks, any subnetwork lacking a majority cannot complete the submission of a Proposal (because it cannot obtain majority responses). Therefore, the system never chooses different values in two separate subnetworks. This ensures that split-brain behavior does not occur.
- **Liveness**: Only the subnetwork containing a majority of nodes, if one exists, can continue providing service. If a partition leaves no subnetwork with a majority (for example, 5 nodes split into 2+2+1), the entire system suspends service until the partition is resolved.

### 6.4 Theoretical Analysis of Performance Complexity

#### 6.4.1 Message Complexity

**Theorem 6.6** (Message Complexity): The order of message volume in a single Basic Paxos consensus instance.

- **Best case (no contention)**:
  - Prepare phase: $N$ requests + $N$ responses (broadcast to all Acceptors)
  - Accept phase: $N$ requests + $N$ responses
  - Total: $4N$ messages, namely $O(N)$.
- **Worst case (persistent contention)**:
  - When $k$ Proposers compete concurrently and none yields, each Proposer may need to retry multiple times.
  - The total message count may reach $O(k \times N \times \text{rounds})$, with no theoretical upper bound.

**Optimization recommendation**: In Multi-Paxos, omitting the Prepare phase reduces steady-state message complexity to $2N$ (the Accept phase only).

#### 6.4.2 Time Complexity

**Theorem 6.7** (Time Complexity): The number of network round trips (RTTs) required to reach consensus.

- **Basic Paxos**: Requires 2 RTTs (Prepare 1 RTT + Accept 1 RTT).
- **Multi-Paxos**: Requires only 1 RTT (the Accept phase) once the Leader is stable.

This results in relatively high latency costs for Paxos deployments over wide-area networks (WANs). Therefore, core consensus groups are generally recommended for deployment in metropolitan active-active environments or low-latency networks.

#### 6.4.3 Space Complexity

**Theorem 6.8** (Space Complexity): Persistent storage requirements per node.

Each Acceptor needs to persist only 3 variables:

1. `minProposal: Minimum promised proposal number.
2. `acceptedProposal: Accepted proposal number.
3. `acceptedValue: Accepted proposal value.

Space complexity is $O(1)$ (assuming a fixed value size) or $O(\text{value\_size})$. This makes Paxos highly suitable for resource-constrained environments.

### 6.5 Theoretical Comparison with Other Consensus Algorithms

To comprehensively evaluate the position of Paxos, we compare it with Raft, PBFT, and EPaxos.

#### 6.5.1 Detailed Comparative Analysis

| Algorithm | Message Complexity (Single Instance) | Time Complexity (RTT) | Fault Type | Fault-Tolerance Bound | Core Characteristics |
| :-------------- | :-------------------------------- | :------------------------------ | :-------- | :-------- | :---------------------------------- |
| **Basic Paxos** | $O(N)$ (no contention) / $O(N^2)$ (contention) | 2 RTT | Crash | $f < N/2$ | Theoretical cornerstone, peer-to-peer structure, livelock risk |
| **Multi-Paxos** | $O(N)$ | 1 RTT (steady state) | Crash | $f < N/2$ | Introduces a Leader, performance optimization, industry standard |
| **Raft** | $O(N)$ | 1 RTT (steady state) | Crash | $f < N/2$ | Strong Leader, easy to understand and implement, log replication |
| **PBFT** | $O(N^2)$ | 3 RTT | Byzantine | $f < N/3$ | Byzantine fault tolerance, suitable for permissioned blockchains, high overhead |
| **EPaxos** | $O(N)$ | 1 RTT (conflict-free) / 2 RTT (with conflicts) | Crash | $f < N/2$ | Leaderless, high concurrency, relies on dependency graphs |

#### 6.5.2 Summary and Algorithm Selection Recommendations

- **Paxos (Basic/Multi)**: Suitable for scenarios requiring extremely high reliability and development teams with a strong background in distributed systems theory (such as Google Chubby and Spanner).
- **Raft**: Suitable for most engineering implementations, with a rich open-source ecosystem (such as etcd, Consul, and TiKV), and easy to debug and maintain.
- **PBFT**: Used only in scenarios requiring protection against malicious nodes (such as consortium blockchains), because of its considerable performance overhead.
- **EPaxos**: Suitable for geographically distributed deployments (Geo-Replication) with relatively few write conflicts, providing better latency performance.

## 7. Theoretical Application Domains of Paxos

Paxos is not merely a specific consensus protocol; it is also a theoretical cornerstone for constructing modern distributed systems. From state machine replication models to strong consistency guarantees, and from fault-tolerant design to highly available architectures, the principles of Paxos permeate every level of distributed computing. This chapter examines the central position of Paxos in distributed systems theory and how it guides the design and implementation of technologies ranging from traditional databases to emerging blockchain and cloud-native systems.

### 7.1 Theoretical Foundations of Distributed Systems

As a theoretical cornerstone of distributed consensus, the Paxos algorithm family provides an important foundation for the following research domains.

#### 7.1.1 State Machine Replication

State machine replication (SMR) is a standard method for implementing fault-tolerant services. Its theoretical foundation is a deterministic state machine $S = (Q, \Sigma, \delta, q_0, F)$, where $Q$ is the set of states, $\Sigma$ is the set of inputs, and $\delta$ is the state transition function. The fundamental requirement of SMR is that if multiple replicas begin in the same initial state $q_0$ and execute the same sequence of operations $op_1, op_2, \ldots, op_n$ in the same order, they will ultimately reach identical states and produce identical outputs [16].

The key role of Paxos in SMR is **ordering**. It ensures that all non-faulty replicas can agree on a globally consistent ordering of the input operation sequence [1,2]. Through Paxos, distributed systems can maintain strong consistency among state machine replicas even when some nodes fail, thereby providing highly available, fault-tolerant services.

#### 7.1.2 Distributed Data Consistency Models

Within the hierarchy of distributed consistency models, Paxos provides the highest level of guarantees. As illustrated below, the consistency models are arranged from strongest to weakest:

```text
Strong Consistency
    ↓
Linearizability ← Guaranteed by Paxos
    ↓
Sequential Consistency
    ↓
Causal Consistency
    ↓
Eventual Consistency
```

Paxos guarantees **linearizability**, meaning that once an operation completes, its effects are visible to all subsequent read operations, and operations appear to occur atomically and instantaneously [1,2,16]. Within the framework of the CAP theorem, Paxos belongs to the **CP** (Consistency & Partition Tolerance) class of systems: when a network partition occurs, data consistency is prioritized, sacrificing some availability when necessary. This makes Paxos a preferred theoretical foundation for constructing strongly consistent storage systems such as Spanner and Etcd.

### 7.2 Principles of Distributed Algorithm Design

#### 7.2.1 Design Patterns of Consensus Algorithm Families

The design of Paxos embodies several general design patterns for distributed consensus algorithms:

1. **Two-Phase Commit**: The Prepare-Promise and Accept-Accepted phases separate the acquisition of the right to propose from confirmation of the proposal value, effectively resolving concurrency conflicts.
2. **Quorum-based Decision**: The majority mechanism of $N/2 + 1$ ensures system liveness and safety while avoiding single points of failure.
3. **Global Partial Ordering (Global Ordering)**: Monotonically increasing proposal numbers establish a total ordering of events in asynchronous systems.

These patterns have given rise to numerous algorithmic variants suited to different scenarios. **Fast Paxos** optimizes latency by reducing message rounds; **Multi-Paxos** introduces a stable Leader role to improve throughput; **Generalized Paxos** permits concurrent execution of nonconflicting operations; and **Vertical Paxos** focuses on dynamic membership changes (reconfiguration).

#### 7.2.2 Theoretical Framework of Fault-Tolerant Systems

Within the hierarchy of distributed system failure models, failures can be classified in increasing order of severity as timing failures, omission failures, crash failures, malicious failures, and Byzantine failures.

Paxos primarily addresses **crash faults**, in which nodes may stop responding at any time and never recover, but do not send fabricated messages. Paxos demonstrates that in asynchronous network environments, the system can reach consensus as long as the number of faulty nodes satisfies $f < N/2$. This theoretical bound establishes a safe operating range for fault-tolerant system design while also identifying its limitations: it cannot directly address Byzantine failures involving malicious behavior, which generally require more complex algorithms such as PBFT.

### 7.3 Distributed System Architecture Design

#### 7.3.1 Consensus Layer Architecture Pattern

In the layered architecture of modern distributed systems, Paxos typically resides in the core **Consensus Layer**, serving as a bridge between the layers above and below it:

```text
Application Layer
    ↓
State Machine Layer
    ↓
Consensus Layer ← Position of Paxos
    ↓
Network Layer
    ↓
Storage Layer
```

This architectural design follows the principle of **separation of concerns**. The consensus layer resolves underlying node coordination and data consistency problems, providing standardized log replication services to the state machine layer, while the application layer concentrates on implementing business logic. This modular design enables consensus algorithms such as Raft and Paxos to be replaced or upgraded like plug-ins without affecting higher-level business functionality.

#### 7.3.2 Theoretical Foundations of Highly Available Systems

High availability (HA) is generally measured using two key indicators from reliability engineering: **MTBF** (mean time between failures) and **MTTR** (mean time to recovery). The formula for system availability is:
$$ \text{Availability} = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}} $$

> **Academic source**: The MTBF/MTTR availability model is a classical theory in reliability engineering. It was first systematized by the United States Department of Defense in the MIL-HDBK-217 standard and subsequently widely adopted in IEEE standards (IEEE 1413.1) and ITU-T recommendations.

Paxos substantially improves system availability through its fault-tolerance mechanisms:

1. **Increase MTBF**: Eliminating single points of failure ensures that the failure of an individual node does not render the entire service unavailable.
2. **Reduce MTTR**: Automatic primary-backup failover and failure recovery allow service to be restored within a very short time without manual intervention.

### 7.4 Applications in Modern Distributed Systems

#### 7.4.1 Theoretical Foundations of Blockchain Technology

Blockchain technology is fundamentally an extension of distributed consensus theory. In permissioned blockchains and consortium blockchains, Paxos and its variants (such as Raft and PBFT) play important roles.

Unlike the Proof of Work (PoW) mechanism used by public blockchains such as Bitcoin, algorithms in the Paxos family do not rely on competition in computational power; instead, they reach consensus through message passing. This gives them higher throughput and determinism, but generally requires known and trusted (or semi-trusted) node identities, as shown in the following table:

| Mechanism | Theoretical Foundation | Fault-Tolerance Model | Performance Characteristics | Suitable Scenarios |
| :------------- | :--------- | :--------- | :------------- | :---------------- |
| **PoW** | Computational puzzles | Byzantine fault tolerance | Low throughput, high latency | Public blockchains (Bitcoin) |
| **PBFT** | Paxos extension | Byzantine fault tolerance | High throughput, low latency | Consortium blockchains (Fabric) |
| **Raft/Paxos** | Majority voting | Crash fault tolerance | Extremely high throughput | Private blockchains / enterprise systems |

#### 7.4.2 Consistency Guarantees in Cloud-Native Systems

In microservice and cloud-native architectures, Paxos and its derivative protocols, such as Raft, are central to solving distributed coordination problems.

- **Service discovery and configuration management**: Kubernetes' core storage system Etcd is based on Raft (a simplified version of Paxos), ensuring strong consistency of cluster state, configuration information, and metadata [16,17].
- **Distributed locks and coordination**: Google Chubby and Apache ZooKeeper (based on the Paxos-like ZAB protocol) use Paxos to implement highly available distributed lock services, addressing the challenges of cross-service transaction coordination [8,9].
- **Service mesh**: In complex microservice invocation chains, underlying consistency mechanisms ensure global synchronization of routing rules and policy configurations.

---

## 8. Theoretical Extensions and Development of the Paxos Algorithm Family

### 8.1 Evolution of Algorithmic Theory

Following the introduction of Paxos, academia and industry have extensively extended and optimized it to accommodate different application scenarios and performance requirements. These developments primarily concentrate on three dimensions: **reducing message complexity** (such as Multi-Paxos and Fast Paxos), **improving concurrency** (such as EPaxos and Generalized Paxos), and **generalizing application scenarios** (such as Vertical Paxos).

#### 8.1.1 From Basic Paxos to Multi-Paxos

Although Basic Paxos theoretically solves the consensus problem, it faces three major challenges in practical applications. First is **efficiency**: each consensus instance requires a complete two-phase interaction, resulting in $O(n^2)$ message complexity [1,2]. Second is **liveness**: competition among multiple Proposers may cause livelock, preventing the system from reaching consensus [3]. Finally, there is **practicality**: Basic Paxos addresses only a single decision, whereas real systems generally need to reach consensus on a series of consecutive operations [2,5].

Multi-Paxos introduces a **Strong Leader** mechanism, transforming consensus from a competitive process into a coordinated one. Its central improvement extends the scope of the Prepare phase from a single proposal to an entire term.

1. **Leader election and leases**: A unique Leader is elected through one instance of Basic Paxos. During its term (lease), the Leader has exclusive authority over the proposal sequence, eliminating competition among Proposers.
2. **Phase Pipelining**: When the Leader remains stable, subsequent proposals can bypass Phase 1 (Prepare) and proceed directly to Phase 2 (Accept). Learners need only monitor the Leader's confirmation messages.

This improvement reduces steady-state message exchange rounds from 2 RTT to 1 RTT and message complexity from $O(n^2)$ to $O(n)$.

Let $L$ be the current Leader. For a consecutive proposal sequence $\{v_1, v_2, \ldots, v_k\}$:

- **Total ordering**: $L$ assigns each proposal $v_i$ a strictly increasing, globally unique number $n_i$, ensuring linearizability of operations.
- **Lease window**: $L$ retains its authority within the time window $[t_{start}, t_{end}]$. If $L$ crashes, the system falls back to Basic Paxos to conduct another election.
- **Batch optimization**: $L$ can bundle several proposals into a single Accept message, further improving throughput.

#### 8.1.2 Directions of Theoretical Optimization

Academic research on Paxos optimization primarily follows two paths:

| Optimization Direction | Representative Algorithm | Core Principle | Theoretical Cost |
| :----------------- | :------------------------- | :------------------------------------------------ | :--------------------------------- |
| **Message complexity optimization** | **Fast Paxos** [13] | Clients propose directly to Acceptors; 1 RTT in the absence of conflicts | Requires a larger quorum ($\approx 3N/4$) |
|                    | **Cheap Paxos** [14] | Reduces the number of nodes participating in consensus by using auxiliary nodes | Failure recovery time may increase |
| **Concurrency optimization** | **Generalized Paxos** [12] | Exploits the commutativity of operations to permit concurrent submissions | Extremely complex protocol logic |
|                    | **EPaxos** [10] | Decentralizes leadership and resolves conflicts using dependency graphs | High dependency-graph maintenance overhead |

#### 8.1.3 Fast Paxos: Extreme Optimization of Message Rounds

Fast Paxos challenges the two-tier Proposer-Acceptor structure of classic Paxos by allowing **clients to send proposals directly to Acceptors**. Its central assumption is that reducing RTT is more important than reducing message volume in high-latency environments such as wide-area networks.

1. **Fast Path**: In the absence of conflicts, the Client sends Accept messages directly to the set of Acceptors. If a majority of Acceptors accept the value, consensus is reached. This achieves theoretically optimal latency (1 RTT).
2. **Collision Recovery**: When concurrent proposals from multiple Clients cause Acceptors to receive inconsistent values, the system automatically detects the conflict and falls back to the classic Basic Paxos procedure (Slow Path), with the Coordinator resolving the decision.

Let $p$ be the probability of a conflict between concurrent proposals in the system. The performance benefit of Fast Paxos depends on the magnitude of $p$. The expected number of message rounds $E[\text{rounds}]$ is:

$$ E[\text{rounds}] = 1 \cdot (1-p) + 3 \cdot p = 1 + 2p $$

> **Derivation**:
>
> - **No conflict ($1-p$)**: The direct path requires 1 RTT.
> - **Conflict ($p$)**: Conflict detection and fallback (1 RTT) + Basic Paxos recovery (2 RTT) $\approx$ 3 RTT.
> - **Conclusion**: When $p < 0.5$, Fast Paxos outperforms Basic Paxos (2 RTT). This indicates that Fast Paxos is suitable for **low-contention, high-latency** network environments.

#### 8.1.4 EPaxos: Leaderless Parallel Consensus

EPaxos (Egalitarian Paxos) entirely abandons the single-Leader design of Multi-Paxos, implementing **fully decentralized** parallel consensus [10]. It addresses the bandwidth bottleneck and single-point latency problems associated with Leader nodes in wide-area network deployments.

Rather than imposing a global linear ordering on all commands, EPaxos establishes a partial order based on **dependencies**:

1. **Dynamic dependencies**: When accepting a command, each replica records conflicts between that command and concurrent commands (the dependency set).
2. **Graph ordering**: All replicas exchange dependency information to construct an identical local **command dependency graph**.
3. **Deterministic execution**: A deterministic algorithm, such as Tarjan's algorithm, is used to topologically sort the dependency graph, producing a consistent execution sequence.

In terms of complexity and performance, EPaxos demonstrates substantial advantages. Its worst-case message complexity is $O(n^2)$, but commits require only 1 RTT along the conflict-free Fast Path. By abandoning the single-Leader design, it allows all nodes to process proposals, achieving perfectly balanced load distribution. This makes it particularly suitable for cross-data-center (geo-replicated) deployments, effectively reducing average system latency.

### 8.2 Integration with Other Theories

#### 8.2.1 Game Theory and Mechanism Design

Traditional distributed consensus assumes that nodes are honest but may fail (crash faults), whereas decentralized scenarios such as blockchain introduce the assumption of rational nodes.

- **Nash equilibrium and incentive compatibility**: Researchers use game theory to analyze the behavior of Paxos participants, demonstrating that under specific punishment/reward mechanisms, **honest execution of the protocol** is a Nash equilibrium strategy for all participants.
- **Economic interpretation of Byzantine fault tolerance**: Algorithms such as PBFT can be viewed as a form of mechanism design that ensures system safety by increasing the cost of malicious behavior (computational effort or collateralized assets).

#### 8.2.2 Information Theory and Complexity Theory

From the perspective of information theory, Paxos addresses the theoretical boundaries of communication in distributed systems:

- **Communication complexity lower bound**: Existing research has demonstrated that reaching consensus in an asynchronous network requires at least $\Omega(n)$ messages. Multi-Paxos achieves this theoretical lower bound in steady state.
- **Time complexity lower bound**: When failures are possible, consensus protocols require at least two interaction steps (Prepare/Accept semantics). The 1 RTT of Fast Paxos exploits the principle of optimistic execution and does not violate this theoretical lower bound, because it falls back to the classic procedure when conflicts occur.

### 8.3 Future Research Directions

#### 8.3.1 Consensus Under Emerging Computing Models

As computing architectures evolve, consensus algorithms face new challenges and opportunities:

- **Quantum computing**: Quantum entanglement may be used to implement quantum consensus without classical communication or to construct Byzantine fault-tolerant protocols resistant to quantum attacks in quantum networks.
- **Edge computing**: In edge environments characterized by heterogeneous devices and unstable networks, traditional majority assumptions may cease to hold. Researchers are exploring new protocols based on **weighted voting** and **local consensus**.

#### 8.3.2 Interdisciplinary Integration: AI for Systems

Machine learning (ML) is reshaping the design of system software:

- **Adaptive parameter tuning**: Reinforcement learning (RL) dynamically adjusts Paxos timeouts, heartbeat intervals, and quorum selection strategies to adapt to fluctuating network conditions.
- **Failure prediction and routing**: Historical data is used to predict node failure probabilities and intelligently select Leader nodes, minimizing fluctuations in availability caused by Leader transitions.
- **Automation of formal verification**: AI-assisted theorem proving (such as Coq and TLA+) lowers the barrier to verifying the correctness of complex distributed protocols [15].

---

## 9. Summary and Future Directions

### 9.1 Theoretical Value and Historical Significance of the Paxos Algorithm Family

The Paxos algorithm family is not only a milestone in distributed systems theory but also a bridge between theoretical computer science and large-scale engineering practice. As the first consensus algorithm proved safe under the constraints of the **FLP impossibility theorem**, Paxos established the theoretical foundations of distributed consensus and introduced the classic design paradigm combining two-phase commit with majority voting.

From the early Google Chubby system to modern cloud-native databases (such as Spanner and TiKV) and blockchain systems, the core ideas of Paxos have become a general standard for constructing highly available, strongly consistent distributed systems. Paxos demonstrates that rigorous mathematical models can be used to build reliable software systems in unreliable network environments [1,2,3].

### 9.2 Long-Term Impact on the Development of Distributed Systems

The introduction of Paxos stimulated research into modern consensus algorithms, establishing a clear evolutionary trajectory:

```text
FLP Impossibility Theorem (1985)
       ↓
Basic Paxos (1989/1998) — Theoretical cornerstone
       ↓
Multi-Paxos & Raft — Industry standards (high performance, ease of understanding)
       ↓
PBFT & HotStuff — Blockchain era (Byzantine fault tolerance)
```

Paxos and its algorithmic variants provide three fundamental pillars for modern distributed systems:

1. **Consistency guarantees**: Implement linearizability, enabling distributed databases to be understood and used like single-machine databases.
2. **Highly available architecture**: Through the state machine replication (SMR) model, establish standard engineering practices for primary-backup replication and automatic failover.
3. **Fault-tolerance bounds**: Define the fault-tolerance limits of distributed systems under different network models (such as $N \ge 2f+1$), providing theoretical upper bounds for system architecture design.

### 9.3 Academic Value and Development of Analytical Skills

An in-depth study of the Paxos algorithm family is an essential step in developing advanced distributed systems reasoning.

- **Training in mathematical rigor**: Learn how to prove the safety of complex concurrent systems using invariants and induction, developing the scientific attitude of trusting proofs rather than intuition.
- **System abstraction skills**: Understand how complex physical failures (network partitions and node crashes) can be abstracted into mathematical models (message loss and process suspension), mastering the fundamental methods of system modeling.

### 9.4 Future Research Directions

Although Paxos theory has matured, new challenges continue to emerge as computing environments evolve:

- **Cross-layer optimization**: Exploit the characteristics of next-generation hardware (such as RDMA and NVM) to overcome software-level performance bottlenecks.
- **Adaptation to new computing paradigms**: Explore the applicability of consensus mechanisms in emerging environments such as edge computing (high latency and weak connectivity) and quantum networks (quantum entanglement).
- **Intelligent operations and maintenance**: Use machine learning (AI for Systems) to predict network jitter and node failures, enabling intelligent Leader scheduling and adaptive parameter tuning.

### 9.5 Learning Recommendations

Readers seeking an in-depth mastery of distributed consensus are advised to follow this progressive, iterative learning path:

1. **Explore the theoretical origins**: Read Lamport's original works, _The Part-Time Parliament_ and _Paxos Made Simple_, to appreciate the original intuition behind the algorithm design [1,2].
2. **Engineering practice**: Attempt to implement a simplified version of Raft or Multi-Paxos, deepening understanding by handling edge cases such as log truncation and membership changes.
3. **Source code study**: Analyze the source code of production-grade systems (such as Etcd and ZooKeeper) in depth to understand how theoretical models are transformed into robust industrial code [8,9].

### 9.6 Concluding Remarks

The Paxos algorithm family is a crown jewel of theoretical computer science, addressing some of the most challenging engineering problems through an exceptionally simple mathematical model. As distributed systems increasingly become the infrastructure of digital society, mastery of Paxos is not only essential for technical professionals but also key to understanding the underlying logic of modern computing architectures.

As technology continues to evolve, the principles of fault tolerance, consensus, and consistency embodied in Paxos will continue to have an impact across an increasingly broad range of domains. Understanding this classic algorithm family in depth both preserves the theoretical tradition of computer science and provides essential preparation for future technological challenges.

---

## 10. Appendix: Glossary

This glossary contains all important terms related to distributed systems and the Paxos algorithm used in this document, arranged alphabetically for convenient reference and understanding.

### 10.1 Key Terms

| Term | Definition | Explanation |
| :----------------------------------------------- | :------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| **Safety** | The property that a system never produces an incorrect result. In distributed consensus, safety ensures that all correct processes agree on the same value. | **Related concepts**: Liveness, consistency. **Application**: Paxos prioritizes safety, preferring to suspend service rather than produce incorrect results even during network partitions or node failures. |
| **Safety-First Strategy** | A design principle that prioritizes preventing incorrect system results. | **Implementation**: Ensures consistency through a two-phase protocol and majority mechanism. **Related concept**: Eventual liveness. |
| **Byzantine Failure** | A failure type in which a process may send arbitrary erroneous messages, including malicious behavior. | **Comparison**: Easier to handle than crash failures. **Related concepts**: Crash failure, PBFT. |
| **Concurrent Conflicts** | Conflicts arising from the simultaneous execution of multiple operations. | **Scenario**: Multiple Proposers simultaneously propose different values. **Solution**: Resolve conflicts using proposal numbers and the two-phase protocol. |
| **Partial Failures** | A situation in which some system components fail while others operate normally. | **Challenge**: Some Acceptors may fail during the agreement process. |
| **Partial Synchrony** | The assumption that a network becomes synchronous after some point in time. | **Purpose**: Paxos relies on this assumption to guarantee liveness. **Related concept**: Failure detector. |
| **Split-Brain** | A problem in which network partitions cause multiple subsystems to simultaneously consider themselves the primary system. | **Risk**: May result in inconsistent data and conflicting system states. **Solution**: Use a majority mechanism to prevent split-brain. |
| **Crash Failure** | A failure type in which a process stops executing but does not send erroneous messages. | **Characteristics**: The process stops responding entirely; it does not send erroneous messages; it can be detected through timeouts. **Comparison**: Easier to handle than Byzantine failures. **Related concept**: Byzantine failure. |
| **Majority Quorum** | A set containing more than half of the nodes, used to ensure consistent decisions in distributed systems. | **Formula**: $\lfloor \frac{n}{2} \rfloor + 1$. **Importance**: Any two majority quorums intersect, guaranteeing consistency. **Related concepts**: Quorum size, fault tolerance. |
| **Distributed Systems** | Systems composed of multiple independent computing nodes connected through a network that cooperate to complete tasks. | **Characteristics**: Node distribution, concurrent execution, independent failures, resource sharing. **Challenges**: Network partitions, concurrent conflicts, partial failures, and others. **Related concepts**: Consensus problem, consistency theory. |
| **FLP Impossibility Theorem** | A theoretical result proving that safety and liveness cannot both be guaranteed by consensus algorithms in asynchronous networks [3]. | **Core result**: Even with one process failure in an asynchronous network, no deterministic consensus algorithm guarantees termination. **Related concepts**: Asynchronous environment, safety, liveness. |
| **Non-triviality** | A fundamental requirement of consensus algorithms that ensures they do not produce meaningless results (such as always returning a predetermined value). | **In Paxos**: The ultimately chosen value must have actually been proposed by some Proposer. **Related concept**: Validity. |
| **Consensus Algorithm** | An algorithm used to enable multiple nodes in a distributed environment to agree on a value. | **Fundamental properties**: Agreement, validity, termination. **Representative algorithms**: Paxos, Raft, PBFT. |
| **Consensus Problem** | The problem of multiple nodes in a distributed system reaching agreement on a value or decision. | **Importance**: A foundation of distributed systems theory and the core of state machine replication. **Challenges**: Asynchronous, unreliable networks and node failures. |
| **Probabilistic Termination** | The property that an algorithm terminates within finite time with high probability. | **Implementation**: Randomization, exponential backoff. **Significance**: Provides practical termination guarantees. |
| **Failure Uncertainty** | The problem of being unable to distinguish process crashes from network delays. | **Challenge**: Accurately determining node status in asynchronous environments is difficult. |
| **Failure Detector** | A mechanism used to detect node failures within a system. | **Types**: ◇S (eventually strong), ◇W (eventually weak). **Purpose**: Helps Paxos guarantee liveness. **Related concept**: Partial synchrony assumption. |
| **Failure Recovery** | The ability of a system to recover from a failed state to normal operation. | **Implementation**: Failed nodes automatically synchronize the latest state after reconnecting. |
| **Livelock** | A state in which a system continues executing but cannot make progress. | **Cause**: Message loss or delay prevents termination (for example, competition among Proposers). **Solution**: Randomization, exponential backoff. |
| **Live Processes** | Processes operating normally and capable of responding to messages. | **Requirement**: Paxos requires at least $f + 1$ live processes. |
| **Liveness** | The property that a system eventually produces a correct result (eventually terminates). | **Challenge**: Guaranteeing both safety and liveness in asynchronous environments is difficult. **Related concepts**: Safety, termination. |
| **Acceptor** | A role responsible for accepting or rejecting proposals, maintaining `promised_n, `accepted_n, and `accepted_value. | **Related concepts**: Proposer, Learner, majority quorum. |
| **Process** | An independent computing entity in a distributed system (physical machine, virtual machine, or process). | **Roles**: Proposer, Acceptor, Learner. |
| **Quorum Size** | The minimum number of nodes participating in a decision. Usually $\lfloor \frac{n}{2} \rfloor + 1$. | **Purpose**: Ensures quorum intersection and guarantees consistency. |
| **Two-Phase Commit** | The core protocol mechanism of Paxos, comprising the Prepare and Accept phases. | **Related concepts**: Proposer, Acceptor. |
| **Determinism** | A constraint requiring the algorithm to make a decision within a finite number of steps. | **Challenge**: Conflicts with asynchrony and failure uncertainty. |
| **Fault Tolerance** | The ability of a system to continue operating normally when some components fail. | **Implementation**: Redundancy, majority mechanisms [1,2]. |
| **System Model** | An abstract framework describing the behavior and constraints of distributed systems. | **Components**: Process and communication models, failure and fault-tolerance models, network and timing assumptions. |
| **State Machine Replication** | A technique for achieving fault tolerance by replicating identical state machines across multiple nodes. | **Foundation**: A consensus algorithm is needed to ensure consistent operation sequences [1,2]. |
| **Proposer** | A role responsible for initiating proposals and advancing consensus through a two-phase protocol. | **Related concepts**: Acceptor, Learner, two-phase commit. |
| **Network Partition** | A network failure that divides a system into multiple subclusters unable to communicate with one another. | **Consequence**: Split-brain risk. **Countermeasure**: Majority mechanism. |
| **Network Anomalies** | Conditions including message loss, delay, duplication, and reordering. | **Impact**: May cause livelock. |
| **Learner** | A role responsible for learning chosen values by listening for Accepted messages. | **Related concepts**: Proposer, Acceptor, state machine replication. |
| **Consistency** | All correct processes must agree on the same value. | **Related concepts**: Validity, termination. |
| **Consistency Theory** | A theoretical framework studying data consistency guarantees in distributed systems. | **Development**: Advances fault-tolerant computing. |
| **Validity** | A decided value must have been proposed by some process. | **Purpose**: Ensures non-triviality. |
| **Asynchronous Environment** | An environment with no upper bounds on process execution speed or message delay. | **Challenge**: Failures cannot be accurately detected (FLP theorem). **Related concepts**: FLP impossibility theorem, failure detector. |
| **Asynchronous Message Passing** | A communication model without timing guarantees for message delivery. | **Characteristics**: Message loss, delay, and reordering. **Countermeasures**: Retransmission, sequence numbers. |
| **Asynchrony** | Uncertainty in process execution and message delivery times within a system. | **Impact**: Difficult failure detection. |
| **Asynchronous Network Model** | A communication model in which network transmission delays have no upper bound. | **Application**: Paxos guarantees safety under this model. |
| **Correctness** | The property that an algorithm produces results conforming to its specification. | **Verification**: Formal methods. |
| **Termination** | All correct processes eventually make a decision. | **Challenge**: Difficult to guarantee in asynchronous environments. **Solution**: Probabilistic termination. |
| **Eventual Liveness** | The property that a system eventually produces a correct result. | **Implementation**: Failure detectors, eventual synchrony assumptions. **Related concept**: Safety-first strategy. |

### 10.2 Notation

This section lists the main mathematical symbols and variables used in the document to help readers quickly locate and understand algorithm descriptions.

#### 10.2.1 Basic Symbols and State Variables

| Symbol | Meaning | Explanation |
| :------------------------- | :----------------------- | :------------------------------------------- |
| **$n$** | Proposal Number | Identifies the uniqueness and priority of a proposal |
| **$v$** | Proposal Value | The specific value on which consensus is to be reached |
| **$\langle n, v \rangle$** | Proposal | Data structure containing a proposal number and value |
| **$promised\_n$** | Highest promised proposal number | An Acceptor no longer accepts Prepare requests with numbers $< promised\_n$ |
| **$accepted\_n$** | Accepted proposal number | The number of the proposal most recently accepted by an Acceptor |
| **$accepted\_value$** | Accepted proposal value | The specific value most recently accepted by an Acceptor |

#### 10.2.2 Set and Logical Symbols

| Symbol | Meaning | Explanation |
| :-------------------- | :------------------ | :-------------------------- |
| **$Q$** | Majority set (Quorum) | $\|Q\| > \|A\|/2$, ensuring intersection |
| **$R$** | Set of Promise responses | Set of responses received during the Prepare phase |
| **$A$** | Set of Acceptors | All Acceptor nodes in the system |
| **$P$** | Set of Proposers | All Proposer nodes in the system |
| **$\forall$** | Universal quantifier | "For all" |
| **$\exists$** | Existential quantifier | "There exists" |
| **$\wedge$ / $\vee$** | Logical AND / logical OR | |
| **$\rightarrow$** | Logical implication | "If ... then ..." |

#### 10.2.3 Message Types

| Message | Parameters | Explanation |
| :----------- | :-------------------------------- | :------------------------- |
| **Prepare** | $n$ | Prepare request |
| **Promise** | $n, accepted\_n, accepted\_value$ | Promise response, reporting an accepted proposal |
| **Accept** | $n, v$ | Accept request |
| **Accepted** | $n, v$ | Acceptance response |
| **NACK** | $promised\_n$ | Rejection response |

---

## 11. References

[1] **Lamport, L.** (1998). The Part-Time Parliament. _ACM Transactions on Computer Systems_, 16(2), 133-169. DOI: 10.1145/279227.279229

[2] **Lamport, L.** (2001). Paxos Made Simple. _ACM SIGACT News_, 32(4), 18-25. DOI: 10.1145/568425.568433

[3] **Fischer, M. J., Lynch, N. A., & Paterson, M. S.** (1985). Impossibility of distributed consensus with one faulty process. _Journal of the ACM_, 32(2), 374-382. DOI: 10.1145/3149.214121

[4] **Chandra, T. D., Hadzilacos, V., & Toueg, S.** (1996). The weakest failure detector for solving consensus. _Journal of the ACM_, 43(4), 685-722. DOI: 10.1145/234533.234549

[5] **Chandra, T. D., Griesemer, R., & Redstone, J.** (2007). Paxos Made Live: An Engineering Perspective. _Proceedings of the 26th Annual ACM Symposium on Principles of Distributed Computing (PODC '07)_, 398-407. DOI: 10.1145/1281100.1281103

[6] **Burrows, M.** (2006). The Chubby lock service for loosely-coupled distributed systems. _Proceedings of the 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06)_, 335-350. USENIX Association.

[7] **Hunt, P., Konar, M., Junqueira, F. P., & Reed, B.** (2010). ZooKeeper: Wait-free coordination for Internet-scale systems. _Proceedings of the 2010 USENIX Annual Technical Conference (USENIX ATC '10)_, 145-158. USENIX Association.

[8] **Ongaro, D., & Ousterhout, J.** (2014). In Search of an Understandable Consensus Algorithm. _Proceedings of the 2014 USENIX Annual Technical Conference (USENIX ATC '14)_, 305-319. USENIX Association.

[9] **Castro, M., & Liskov, B.** (1999). Practical Byzantine Fault Tolerance. _Proceedings of the 3rd USENIX Symposium on Operating Systems Design and Implementation (OSDI '99)_, 173-186. USENIX Association.

[10] **Moraru, I., Andersen, D. G., & Kaminsky, M.** (2013). There is more consensus in Egalitarian parliaments. _Proceedings of the 24th ACM Symposium on Operating Systems Principles (SOSP '13)_, 358-372. DOI: 10.1145/2517349.2517350

[11] **Howard, H., Schwarzkopf, M., Madhavapeddy, A., & Crowcroft, J.** (2016). Flexible Paxos: Quorum intersection revisited. _Proceedings of the 20th International Conference on Principles of Distributed Systems (OPODIS '16)_, 25:1-25:14. DOI: 10.4230/LIPIcs.OPODIS.2016.25

[12] **Lamport, L.** (2005). Generalized Consensus and Paxos. _Microsoft Research Technical Report MSR-TR-2005-33_.

[13] **Lamport, L.** (2006). Fast Paxos. _Distributed Computing_, 19(2), 79-103. DOI: 10.1007/s00446-006-0005-x

[14] **Corbett, J. C., Dean, J., Epstein, M., et al.** (2013). Spanner: Google's Globally Distributed Database. _ACM Transactions on Computer Systems_, 31(3), 8:1-8:22. DOI: 10.1145/2491245

[15] **Baker, J., Bond, C., Corbett, J. C., et al.** (2011). Megastore: Providing Scalable, Highly Available Storage for Interactive Services. _Proceedings of the 5th Biennial Conference on Innovative Data Systems Research (CIDR '11)_, 223-234.

[16] **Cachin, C., Guerraoui, R., & Rodrigues, L.** (2011). _Introduction to Reliable and Secure Distributed Programming_ (2nd ed.). Springer-Verlag. DOI: 10.1007/978-3-642-15260-3

[17] **Lynch, N. A.** (1996). _Distributed Algorithms_. Morgan Kaufmann Publishers.

[18] **Attiya, H., & Welch, J.** (2004). _Distributed Computing: Fundamentals, Simulations, and Advanced Topics_ (2nd ed.). John Wiley & Sons.

---

## 12. Reference Websites

1. **Juan Ignacio Vimberg**: [Paxos Playground](https://jivimberg.io/paxos-playground/src/main/html/)
