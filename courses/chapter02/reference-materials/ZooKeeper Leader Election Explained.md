# ZooKeeper Leader Election Explained in Detail

## Abstract

**Apache ZooKeeper** is an open-source distributed coordination service [1], widely used in distributed systems for configuration management, naming services, distributed locks, and similar applications.

**Leader election** is a core mechanism for the normal operation of a ZooKeeper cluster. It ensures that the cluster has exactly one Leader node at any given time to coordinate transaction processing. This article analyzes ZooKeeper's **Leader election** algorithm in depth and uses concrete scenarios involving a **three-node cluster** to describe the election process under different circumstances, including **initial startup**, **cluster restart**, and **node crashes**.

---

## 1. Introduction

Coordination services play a crucial role in distributed systems. As a top-level project of the Apache Software Foundation, **ZooKeeper** provides highly available coordination services for distributed applications [1]. Its core **ZAB (ZooKeeper Atomic Broadcast) protocol** [2] ensures cluster consistency and availability through **Leader election**.

**Leader election** is fundamental to ZooKeeper cluster management. It determines which node assumes the coordinator role, processes all write requests, and synchronizes state changes with other nodes. Understanding how **Leader election** works is important for operating and maintaining ZooKeeper clusters, troubleshooting problems, and optimizing performance.

---

## 2. Fundamentals of ZooKeeper Cluster Architecture

### 2.1 Cluster Architecture Overview

ZooKeeper clusters adopt a primary-replica architecture and use election mechanisms to ensure high availability and data consistency [1,6].

#### 2.1.1 Node Roles and Responsibilities

A `ZooKeeper` cluster adopts a primary-replica architecture with three node roles:

| Node Role | Main Responsibilities | Voting Rights | Number Allowed |
|----------|----------|--------|----------|
| **Leader** | Process write requests, coordinate transactions, maintain cluster state | Yes | Exactly 1 |
| **Follower** | Process read requests, participate in voting, synchronize data | Yes | Multiple |
| **Observer** | Process read requests, synchronize data, do not participate in voting | No | Multiple (optional) |

#### 2.1.2 Cluster Size Design Principles

A `ZooKeeper` cluster typically uses an odd number of nodes to ensure that a majority quorum can be formed during a network partition:

| Cluster Size | Fault Tolerance | Minimum Quorum | Suitable Scenario |
|----------|----------|------------|----------|
| **3 nodes** | Tolerates 1 failure | 2 | Development and testing environments |
| **5 nodes** | Tolerates 2 failures | 3 | Production environments |
| **7 nodes** | Tolerates 3 failures | 4 | High-availability requirements |

### 2.2 Core Concepts of the Election Mechanism

#### 2.2.1 Vote Format and Comparison Algorithm

**Vote format**:

`ZooKeeper` uses a four-tuple vote format [1,6]: `(leader, zxid, peerEpoch, electionEpoch)`

- **leader**: The **node ID** of the proposed `Leader`
- **zxid**: The latest **transaction ID** of the proposed node
- **peerEpoch**: The proposed node's `epoch` value
- **electionEpoch**: The current election round

**Comparison algorithm**:

When a node receives another node's vote, it compares the following factors in order of priority [1,6]:

1. **electionEpoch comparison**:
   - If the received `electionEpoch` > the local `electionEpoch`, update the local election round and accept the vote.
   - If the received `electionEpoch` < the local `electionEpoch`, ignore the vote.
   - If they are equal, proceed to the next comparison.

2. **peerEpoch comparison**:
   - A higher value has higher priority, reflecting the relative freshness of the node's data version.
   - If the values differ, select the candidate with the higher `peerEpoch`.
   - If they are equal, proceed to the next comparison.

3. **zxid comparison**:
   - A **64-bit** transaction identifier; a higher value has higher priority.
   - Ensures that the node with the most recent data is selected as `Leader`.
   - If the values differ, select the candidate with the higher `zxid`.
   - If they are equal, proceed to the next comparison.

4. **leader (myid) comparison**:
   - Node identifier; a higher value has higher priority.
   - Used to break ties when all preceding conditions are equal.
   - Select the node with the higher `leader` value (the candidate's `myid`).

#### 2.2.2 Epoch Concepts Explained

**electionEpoch (election round)**:

- **Definition**: A logical clock used during the election process, identifying the current election round.
- **Purpose**: Prevents votes from different rounds from interfering with one another and ensures an orderly election process.
- **When it changes**:
  - When a node enters the LOOKING state, `electionEpoch` increments.
  - When a vote with a higher `electionEpoch` is received, the local value is updated.
- **Lifecycle**: Valid only during the election process; reset after the election concludes.

**peerEpoch (node epoch)**:

- **Definition**: The `epoch` value of the last `Leader` recorded by a node.
- **Purpose**: Reflects the most recent `Leader` term in which the node participated and ensures data consistency.
- **When it changes**:
  - When a new `Leader` is elected, all nodes update to the new `peerEpoch`.
  - After a node restarts, the value is recovered from persistent storage.
- **Lifecycle**: Persistently stored and retained across election rounds.

**Relationship and application scenarios**:

**Comparison of the relationship:**

- **Different levels**: `electionEpoch` is an election-level counter, whereas `peerEpoch` is a cluster-level version number.
- **Different scopes**: `electionEpoch` is valid only during an election, whereas `peerEpoch` remains valid throughout cluster operation.
- **Priority**: When comparing votes, compare `electionEpoch` first (to ensure the same election round), followed by `peerEpoch` (to establish relative data freshness).

**Practical scenario example**: A `Leader` failure during cluster operation triggers a new election.

**Node states**:

- Current cluster `peerEpoch` = 5 (the previous `Leader`'s term)
- **Node A** initiates an election: `electionEpoch = 1`
- **Node B** receives the vote: `electionEpoch = 1`

**After the election concludes**: The new `Leader` has `peerEpoch = 6`

### 2.3 Configuration Parameters and Algorithms

#### 2.3.1 Key Configuration Parameters

**Basic configuration parameters** [6]:

| Parameter | Default Value | Description | Impact |
|------|--------|------|------|
| `tickTime` | **2000ms** | Heartbeat interval | Failure detection speed |
| `initLimit` | **10** | Initial connection timeout multiplier | Cluster startup time |
| `syncLimit` | **5** | Synchronization timeout multiplier | Data consistency guarantees |
| `electionAlg` | **3** | Election algorithm | Election efficiency and reliability |

#### 2.3.2 Election Timing Configuration and Estimation

ZooKeeper election time is affected by multiple configuration parameters:

| Parameter Name | Default Value | Description | Impact |
|----------|--------|------|------|
| **tickTime** | **2000ms** | Basic time unit and heartbeat interval | Failure detection speed |
| **initLimit** | **10** | Timeout for a Follower connecting to the Leader (multiple of tickTime) | Initial synchronization time |
| **syncLimit** | **5** | Timeout for synchronization between a Follower and the Leader (multiple of tickTime) | Data synchronization time |

**Election time estimation [6]**:

**1. Failure detection time**:

- Heartbeat timeout: `tickTime * syncLimit = 2000ms * 5 = 10s`
- Actual detection: Usually completed within **2-5** seconds

**2. Election process duration**:

- Vote exchange: **1-3** seconds (depending on network latency)
- Result confirmation: **1-2** seconds
- Total: **3-8** seconds

**3. Complete recovery time**:

- Failure detection + election process + data synchronization: Typically **10-20** seconds

#### 2.3.3 Election Algorithm Configuration Explained

`ZooKeeper supports multiple election algorithms, configured through the electionAlg parameter:`

| Algorithm Number | Algorithm Name | Status | Description |
|----------|----------|------|------|
| **0** | `LeaderElection` | Deprecated | Original election algorithm, with relatively poor performance |
| **1** | `AuthFastLeaderElection` | Deprecated | Authenticated fast election algorithm |
| **2** | `AuthFastLeaderElection` | Deprecated | UDP version of authenticated fast election |
| **3** | **`FastLeaderElection`** | **Recommended default** | Currently the only supported algorithm |

**FastLeaderElection algorithm characteristics** [1,6]:

- **Efficiency**: Uses TCP connections to reduce network overhead.
- **Reliability**: Supports recovery from network partitions.
- **Consistency**: Strictly compares factors in the priority order (electionEpoch, peerEpoch, zxid, myid).
- **Compatibility**: The only available algorithm since **ZooKeeper 3.6.0**.

**Configuration example**:

```bash
# zoo.cfg configuration file
tickTime=2000
initLimit=10
syncLimit=5
electionAlg=3  # Use the FastLeaderElection algorithm
```

### 2.4 Analysis of Vote Comparison Examples

#### 2.4.1 Selection Based on peerEpoch

> This may occur during a re-election after recovery from a network partition, or during temporary state inconsistency caused by several nodes restarting simultaneously.

- **Vote A:** `(leader=1, zxid=0x500000001, peerEpoch=4, electionEpoch=3)`
- **Vote B:** `(leader=2, zxid=0x500000002, peerEpoch=5, electionEpoch=3)`

**Comparison process:**

1. **electionEpoch:** `3 == 3` (equal; continue comparison)
2. **peerEpoch:** `4 < 5` (select Vote B because Node 2 has a higher `peerEpoch`)

**Result: Select Node 2 as Leader.**

#### 2.4.2 Selection Based on zxid

> Two nodes processed different numbers of transactions during the same `Leader` term, resulting in different `zxid` values. After the current `Leader` crashes, these two Follower nodes participate in a new election.

- **Vote A:** `(leader=1, zxid=0x500000001, peerEpoch=5, electionEpoch=3)`
- **Vote B:** `(leader=2, zxid=0x500000002, peerEpoch=5, electionEpoch=3)`

**Comparison process:**

1. **electionEpoch:** `3 == 3` (equal; continue comparison)
2. **peerEpoch:** `5 == 5` (equal; continue comparison)
3. **zxid:** `0x500000001 < 0x500000002` (select Vote B because Node 2 has a higher zxid)

**Result: Select Node 2 as Leader.**

**Reasoning:** Node 2 has a higher `zxid`, indicating a more recent and complete data state that can ensure data consistency.

#### 2.4.3 Tie-Breaking Based on myid

- **Vote A**: `(leader=1, zxid=0x500000001, peerEpoch=5, electionEpoch=3)`
- **Vote B**: `(leader=2, zxid=0x500000001, peerEpoch=5, electionEpoch=3)`

**Comparison process:**

1. `electionEpoch`: `3 == 3` (equal; continue comparison)
2. `peerEpoch`: `5 == 5` (equal; continue comparison)
3. `zxid`: `0x500000001 == 0x500000001` (equal; continue comparison)
4. `leader`: `1 < 2` (select Vote B because Node 2 has a higher ID)

**Result: Select Node 2 as Leader.**

---

## 3. Initial Startup Election Process in a Three-Node Cluster

This chapter uses a concrete three-node cluster example to demonstrate the election process during initial startup in detail. It focuses on the complete workflow of vote exchange, comparison-based decisions, and state transitions between nodes.

### 3.1 Scenario Setup

Assume that we have a three-node ZooKeeper cluster:

- **Node A**: `myid=1`, `IP=192.168.1.101`
- **Node B**: `myid=2`, `IP=192.168.1.102`
- **Node C**: `myid=3`, `IP=192.168.1.103`

Initial state of all nodes: `peerEpoch=0`, `zxid=0`, `electionEpoch=1`, **state**=`LOOKING`.

Assume that the cluster startup order is A → B → C. We will discuss the election process based on this order.

### 3.2 Startup Order: A → B → C

#### 3.2.1 Node A Starts (t=0s)

**Node A state**: `LOOKING`

**Initial vote**: (`leader=1`, `zxid=0`, `peerEpoch=0`, `electionEpoch=1`)

**Behavior**:

1. **Vote for itself**: `Vote(1, 0, 0, 1)`
2. Attempt to connect to the other nodes (B and C have not started; connections fail).
3. Wait for the other nodes to start.

**Key point**: A single node cannot form a majority quorum (1 < 2), so it continues waiting.

#### 3.2.2 Node B Starts (t=10s)

**Node B state**: `LOOKING`

**Initial vote**: (`leader=2`, `zxid=0`, `peerEpoch=0`, `electionEpoch=1`)

**Vote exchange process**:

1. **Step 1: B sends its vote to A**
   - B → A: `Vote(2, 0, 0, 1)`

2. **Step 2: A receives B's vote and compares the decision factors**
   - A's vote: `(1, 0, 0, 1)`
   - B's vote: `(2, 0, 0, 1)`
   - Comparison result: `electionEpoch equal, peerEpoch equal, zxid equal, myid(2) > myid(1)`
   - A updates its vote: `Vote(2, 0, 0, 1)`

3. **Step 3: A sends its updated vote to B**
   - A → B: `Vote(2, 0, 0, 1)`

4. **Step 4: Vote counting**
   - **Node A**: Supports **Node B** (the first of 2 votes)
   - **Node B**: Supports **Node B** (the second of 2 votes)

**Key point**: Although B has obtained the support of all currently active nodes, the majority quorum has not yet been reached (2 votes ≥ ⌊3/2⌋ + 1 = 2 votes; the requirement is actually satisfied, but confirmation from Node C must be awaited).

#### 3.2.3 Node C Starts (t=20s)

**Node C state**: `LOOKING`

**Initial vote**: (`leader=3`, `zxid=0`, `peerEpoch=0`, `electionEpoch=1`)

**Vote exchange process**:

1. **Step 1: C sends its vote to A and B**
   - C → A: `Vote(3, 0, 0, 1)`
   - C → B: `Vote(3, 0, 0, 1)`

2. **Step 2: A receives C's vote and compares it**
   - A's current vote: `(2, 0, 0, 1)`
   - C's vote: `(3, 0, 0, 1)`
   - Comparison result: `electionEpoch equal, peerEpoch equal, zxid equal, myid(3) > myid(2)`
   - A updates its vote to `Vote(3, 0, 0, 1)`

3. **Step 3: B receives C's vote and compares it**
   - B's current vote: `(2, 0, 0, 1)`
   - C's vote: `(3, 0, 0, 1)`
   - Comparison result: `electionEpoch equal, peerEpoch equal, zxid equal, myid(3) > myid(2)`
   - B updates its vote to `Vote(3, 0, 0, 1)`

4. **Step 4: A and B broadcast their updated votes to all nodes**
   - A → B,C: `Vote(3, 0, 0, 1)`
   - B → A,C: `Vote(3, 0, 0, 1)`

5. **Step 5: Final vote counting**
   - **Node A**: Supports **Node C** (the first of 3 votes)
   - **Node B**: Supports **Node C** (the second of 3 votes)
   - **Node C**: Supports **Node C** (the third of 3 votes)
   - Total: 3 votes support Node C, reaching a majority quorum (3 ≥ 2).

#### 3.2.4 Confirmation of Election Results

**Election results:**

- **Leader**: **Node C** (myid=3)
- **Followers**: **Node A** (myid=1), **Node B** (myid=2)

**State transitions:**

- **Node A**: `LOOKING` → `FOLLOWING`
- **Node B**: `LOOKING` → `FOLLOWING`
- **Node C**: `LOOKING` → `LEADING`

**Subsequent steps:**

1. **Node C** begins Leader initialization.
2. **Node A** and **Node B** connect to the Leader, **Node C**.
3. Enter the data synchronization phase (zxid values are identical; no synchronization is required).
4. The cluster begins normal service.

### 3.3 Timeline Summary

| Timeline | Node A (myid=1) | Node B (myid=2) | Node C (myid=3) |
|--------|----------------|----------------|----------------|
| **t=0s** | **[STARTUP] LOOKING**<br/>Vote: (1,0,0,1) | **[OFFLINE]** | **[OFFLINE]** |
| **t=10s** | **LOOKING**<br/>Vote: (2,0,0,1) | **[STARTUP] LOOKING**<br/>Vote: (2,0,0,1) | **[OFFLINE]** |
| **t=20s** | **LOOKING**<br/>Vote: (3,0,0,1) | **LOOKING**<br/>Vote: (3,0,0,1) | **[STARTUP] LOOKING**<br/>Vote: (3,0,0,1) |
| **t=25s** | **FOLLOWING**<br/>Connect to C | **FOLLOWING**<br/>Connect to C | **LEADING**<br/>Initialize Leader |

---

## 4. Election Mechanisms Under Abnormal Conditions

In real production environments, ZooKeeper clusters encounter various abnormal conditions, each triggering different election mechanisms. This chapter systematically analyzes the election process in such circumstances, including core scenarios such as **cluster restarts**, **node failures**, and **network partitions**.

### 4.1 Cluster Restart Scenario

The **key difference** between a cluster restart and initial startup is that nodes have **historical data states**. We focus on analyzing how zxid is used to select the node with the most recent data as the new Leader.

#### 4.1.1 Scenario Setup and Node States

**Cluster state before restarting:**

Assume that a previously running three-node cluster needs to be restarted in its entirety for maintenance. Its state before the restart is as follows:

- **Node A**: `myid=1`, `peerEpoch=5`, `zxid=0x500000012`, **role**: Follower
- **Node B**: `myid=2`, `peerEpoch=5`, `zxid=0x500000015`, **role**: Leader
- **Node C**: `myid=3`, `peerEpoch=5`, `zxid=0x500000010`, **role**: Follower

**Key information:**

- **Reason for restart**: Planned maintenance, not a failure-induced restart.
- **Data state**: **Node B**, as the previous Leader, possesses the latest transaction ID (`zxid=0x500000015`) [2].
- **Expected result**: **Node B** should be re-elected as Leader.

#### 4.1.2 Restart Order: Followers Restart First (C → A → B)

**Node C restarts (t=0s)**:

- **Node C state**: `LOOKING`
- **Recovered from disk**: `peerEpoch=5`, `zxid=0x500000010`, `myid=3`
- **Discover the existing Leader**: Connect to Node B (current Leader).
- **State transition**: `LOOKING` → `FOLLOWING`
- **Behavior**: Immediately become a `Follower` and synchronize data.

**Node A restarts (t=15s)**:

- **Node A state**: `LOOKING`
- **Recovered from disk**: `peerEpoch=5`, `zxid=0x500000012`, `myid=1`
- **Discover the existing Leader**: Connect to Node B (current Leader).
- **State transition**: `LOOKING` → `FOLLOWING`
- **Behavior**: Immediately become a `Follower` and synchronize data.

**Node B restarts (t=30s)**:

- **Node B state**: `LOOKING`
- **Recovered from disk**: `peerEpoch=5`, `zxid=0x500000015`, `myid=2`
- **Trigger a new election**: Because the `Leader` goes offline, Nodes A and C enter the `LOOKING` state.
- **Initial votes**: Each node votes for itself.
  - Node A: `Vote(1, 0x500000012, 5, 2)`
  - Node B: `Vote(2, 0x500000015, 5, 2)`
  - Node C: `Vote(3, 0x500000010, 5, 2)`

**Vote exchange and election results:**

- **Comparison criterion**: `zxid` takes priority; Node B has the latest `zxid=0x500000015`.
- **Final result**:
  - **Leader**: **Node B** (possesses the latest zxid)
  - **Followers**: **Node A**, **Node C**

#### 4.1.3 Restart Order: Leader Restarts First (B → C → A)

**Node B goes offline (t=0s)**:

- **Node B state**: Offline and restarting (to simplify the analysis, assume that a relatively long time elapses between Node B going offline and completing its restart).
- **Remaining nodes' response**: Nodes A and C detect the Leader failure (heartbeat timeout).
- **Trigger an election**: Nodes A and C enter the `LOOKING` state and begin an election.

**First election round (A and C, t=5s)**:

- **Node A**: `Vote(1, 0x500000012, 5, 1)`
- **Node C**: `Vote(3, 0x500000010, 5, 1)`
- **Vote exchange**: A has a higher `zxid`; C updates its vote to `Vote(1, 0x500000012, 5, 1)`.
- **Election result**: **Node A** is elected temporary Leader (only 2 nodes, satisfying the majority requirement).

**Node C restarts (t=15s)**:

- **Node C state**: `LOOKING`
- **Discover the existing Leader**: Connect to Node A (current Leader).
- **State transition**: `LOOKING` → `FOLLOWING`
- **Behavior**: Immediately become a `Follower` and synchronize data.

> Assume that **Node C** restarts so quickly that, before Node B completes its restart, Node C has already connected to Node A and become a Follower.

**Node B completes its restart (t=30s)**:

- **Node B state**: `LOOKING`
- **Recovered from disk**: `peerEpoch=5`, `zxid=0x500000015`, `myid=2`
- **Discover the existing Leader**: Connect to Node A (current Leader).

**Key determination**: Node B's `zxid=0x500000015` > Node A's `zxid=0x500000012`

**Trigger a new election**:

- **Reason**: Node B possesses more recent data; a new election is required to ensure data consistency.
- **New election process**:
  - Node A: `Vote(1, 0x500000012, 5, 2)`
  - Node B: `Vote(2, 0x500000015, 5, 2)`
  - Node C: `Vote(3, 0x500000010, 5, 2)`
- **Vote exchange**: All nodes update their votes to `Vote(2, 0x500000015, 5, 2)`.

**Final result**:

- **Leader**: **Node B** (possesses the latest zxid)
- **Followers**: **Node A**, **Node C**

**Node A restarts (t=45s)**:

- **Node A state**: `LOOKING`
- **Recovered from disk**: `peerEpoch=5`, `zxid=0x500000012`, `myid=1`
- **Discover the existing Leader**: Connect to Node B (current Leader).
- **State transition**: `LOOKING` → `FOLLOWING`
- **Behavior**: Immediately become a Follower and synchronize data.

**Important note**: This scenario illustrates ZooKeeper's **data consistency guarantee mechanism**: even when a `Leader` already exists, the arrival of a node possessing more recent data triggers a new election to ensure data integrity.

#### 4.1.4 Restart Order: Simultaneous Restart (B, A, and C Almost Simultaneously)

**All nodes restart simultaneously (t=0s)**:

- **Initial state**: All nodes enter the `LOOKING` state.
- **Recovered from disk**:
  - Node A: `peerEpoch=5`, `zxid=0x500000012`, `myid=1`
  - Node B: `peerEpoch=5`, `zxid=0x500000015`, `myid=2`
  - Node C: `peerEpoch=5`, `zxid=0x500000010`, `myid=3`

**Election process**:

- **Initial votes**: Each node votes for itself.
  - Node A: `Vote(1, 0x500000012, 5, 1)`
  - Node B: `Vote(2, 0x500000015, 5, 1)`
  - Node C: `Vote(3, 0x500000010, 5, 1)`

- **Vote exchange and comparison**:
  - Compare `zxid`: B(0x500000015) > A(0x500000012) > C(0x500000010)
  - All nodes update their votes to `Vote(2, 0x500000015, 5, 1)`.

- **Final result**:
  - **Leader**: **Node B** (possesses the latest `zxid`)
  - **Followers**: **Node A**, **Node C**

#### 4.1.5 Summary of Restart Scenarios

| Restart Order | Election Trigger | Leader Selection | Key Characteristics |
|----------|-------------|-------------|----------|
| **Followers restart first** | When the `Leader` restarts | Node with the most recent data | Avoids unnecessary elections |
| **Leader restarts first** | When the `Leader` goes offline | Node with the most recent data | Immediately triggers an election |
| **Simultaneous restart** | During startup | Node with the most recent data | Similar to initial startup election |

**Core principle**: Regardless of the restart order, the node with the latest zxid is always elected Leader, ensuring data consistency.

### 4.2 Node Failure Scenarios

#### 4.2.1 Scenario Setup

Current running cluster state:

- **Leader**: **Node C** (myid=3)
- **Followers**: **Node A** (myid=1), **Node B** (myid=2)
- **Current epoch**: `6`, **latest zxid**: `0x600000020`

#### 4.2.2 Leader Node Crash

**Failure detection (t=0-5s):**

**Heartbeat detection mechanism [6]:**

1. **Normal heartbeat workflow:**
   - The **Leader** sends heartbeats to Followers every `tickTime/2` (default 1 second).
   - **Followers** must respond within `syncLimit * tickTime` (default 10 seconds).

2. **Failure detection process:**
   - **t=0s**: **Node C** (Leader) suddenly crashes and stops sending heartbeats.
   - **t=1-2s**: **Node A** and **Node B** wait for heartbeat messages.
   - **t=3-4s**: No response is received for 3-4 consecutive heartbeat periods.
   - **t=5s**: The `syncLimit` timeout threshold is reached, and the Leader is determined to have failed.

3. **State transitions:**
   - **Node A**: `FOLLOWING` → `LOOKING`
   - **Node B**: `FOLLOWING` → `LOOKING`

**Key configuration parameters:**

- tickTime=2000ms: Basic time unit
- syncLimit=5: Synchronization timeout multiplier (5 × 2s = 10s)
- initLimit=10: Initialization timeout multiplier

**New election round (t=5-8s):**

**Election parameters:**

- `electionEpoch=1` (new election round)
- `peerEpoch=6` (inherited from the original `Leader`'s `epoch`)
- `zxid=0x600000020` (the two nodes have consistent data)

**Detailed voting process:**

1. **Initial voting (t=5s):**
   - **Node A** votes: `(1, 0x600000020, 6, 1)` → votes for itself.
   - **Node B** votes: `(2, 0x600000020, 6, 1)` → votes for itself.

2. **Vote exchange (t=5-6s):**
   - **Node A** receives B's vote and compares the decision factors:
     - `electionEpoch` equal (1)
     - `peerEpoch` equal (6)
     - `zxid` equal (`0x600000020`)
     - `myid`: B(2) > A(1) → **A switches its vote to B**

   - **Node B** receives A's vote, confirms after comparison that it is the preferable candidate, and retains its vote.

3. **Vote confirmation (t=6-7s):**
   - **Node A** sends its updated vote: `(2, 0x600000020, 6, 1)`
   - **Node B** receives A's support, reaching a majority (2/2).

4. **Election result (t=7-8s):**
   - **Node B** is elected the new `Leader`; state: `FOLLOWING` → `LEADING`
   - **Node A** becomes a `Follower`; state: `LOOKING` → `FOLLOWING`

**Key time points:**

- **Failure detection**: 1-5 seconds
- **Re-election**: 5-8 seconds
- **Service recovery**: After 8 seconds

#### 4.2.3 Follower Node Failure

**Single Follower crash:**

- The cluster still satisfies the majority requirement (2 ≥ 2).
- No re-election is triggered; the cluster continues normal service.
- The failed node automatically rejoins after recovery.

**Multiple Follower crashes:**

- When the majority requirement is no longer satisfied, the Leader automatically transitions to `LOOKING`.
- **The cluster stops serving requests and waits for node recovery.**

#### 4.2.4 Recovery of the Original Leader

**Node recovery process:**

1. Load the historical state from disk.
2. Discover that the cluster already has a new Leader.
3. Automatically transition to the `Follower` state.
4. Connect to the current Leader and synchronize data.

### 4.3 Network Partition Scenarios

#### 4.3.1 Characteristics and Impact of Network Partitions

**Definition of a network partition:**
A network partition occurs when a network failure divides cluster nodes into multiple subclusters that cannot communicate with one another [3,4].

**Differences from node crashes:**

| Characteristic | Node Crash | Network Partition |
|------|----------|----------|
| **Node state** | Failed node stops running | All nodes are running |
| **Data processing** | Failed node stops processing requests | Nodes within a partition may continue processing requests |
| **Split-brain risk** | No risk | High risk; requires protection through a majority mechanism |
| **Recovery complexity** | Relatively simple | Complex; data consistency must be checked |

#### 4.3.2 Cluster Behavior During a Partition

**Network partition detection mechanism:**

1. **Connection monitoring:**
   - Each node maintains TCP connections to other nodes.
   - Periodically sends heartbeat messages to check connection status.
   - Connection timeout threshold: `syncLimit * tickTime`

2. **Partition detection process:**
   - **t=0s**: A network failure occurs, interrupting connections between nodes.
   - **t=1-3s**: Nodes attempt to reconnect; heartbeat transmission fails.
   - **t=4-5s**: Consecutive heartbeat failures lead to detection of a network partition.
   - **t=5s**: Partition-handling logic is triggered.

**Scenario setup:**

- **Partition 1**: **Node A** (Leader)
- **Partition 2**: **Node B** + **Node C** (Followers)

**Detailed partition behavior:**

**Partition 1 behavior (Node A):**

1. **Connection detection**: Cannot connect to Nodes B and C.
2. **Majority check**: Current partition size 1 < majority quorum 2.
3. **State transition**: `LEADING` → `LOOKING`
4. **Service suspension**: Stop accepting client write requests.
5. **Await reconnection**: Continue attempting to connect to other nodes.

**Partition 2 behavior (Nodes B + C):**

1. **Leader disconnection detection**: Cannot connect to Leader A.
2. **Majority check**: Current partition size 2 ≥ majority quorum 2.
3. **Trigger an election**: B and C enter the `LOOKING` state.
4. **Election process**: Elect a new Leader based on `zxid` and `myid`.
5. **Service continuation**: The new Leader continues providing service.

**Key mechanisms:**

- The **majority principle** ensures that only one partition can continue providing service [3,4].
- **Connection timeout detection** rapidly identifies network partitions.
- **Automatic state demotion** prevents split-brain problems.

#### 4.3.3 Handling Network Recovery

**Recovery process:**

1. **Connection re-establishment**: Partitioned nodes re-establish network connections and heartbeat communication.

2. **Leader arbitration**:
   - Discover a `Leader` conflict (original `Leader A` vs. new `Leader C`).
   - Compare `peerEpoch`: Partition 2 has a more recent `epoch` (7 > 6).
   - The original `Leader A` is automatically demoted to `Follower`.

3. **Data synchronization**:
   - Examine differences in `zxid` among nodes.
   - Perform incremental synchronization or rollback operations.
   - Ensure data consistency.

4. **Service recovery**: The cluster reunifies and resumes normal service.

**Key mechanisms:**

- **Epoch priority principle**: The more recent `epoch` obtains the `Leader` position [2].
- **Automatic data synchronization**: Repair data based on differences in `zxid` [1,2].

#### 4.3.4 Complex Network Partition Scenarios

**Scenario 1: Multiple Partitions (Five-Node Cluster)**:

**Original cluster**: A(Leader) + B + C + D + E

**Partition results:**

- Partition 1: A + B (2 nodes, < majority quorum 3)
- Partition 2: C (1 node, < majority quorum 3)
- Partition 3: D + E (2 nodes, < majority quorum 3)

**Partition behavior:**

- **All partitions** fail to satisfy the majority requirement.
- **All nodes** transition to the `LOOKING` state.
- **The cluster completely stops providing service** and waits for network recovery.

**Scenario 2: Cascading Partition Recovery**:

```bash
t=0s:   A|B-C|D-E (three partitions)
t=10s:  A-B|C|D-E (B-C connection restored)
t=20s:  A-B-C|D-E (A-C connection restored)
t=30s:  A-B-C-D-E (complete recovery)
```

**Recovery process:**

1. **t=10s**: Partition 1 (A+B) reaches a majority and elects a Leader.
2. **t=20s**: C joins Partition 1; no re-election is needed.
3. **t=30s**: D and E join, and the cluster fully recovers.

**Scenario 3: Asymmetric Partition**:

**Partition type**: Unidirectional network failure

- A → B, C: Connections are normal.
- B, C → A: Connections are interrupted.

**Complex behavior:**

- **Node A** considers the cluster healthy and continues sending heartbeats.
- **Nodes B, C** detect disconnection from the Leader and trigger an election.
- **Potential split-brain risk**: Strict majority checks are required.

---

## 5. Summary

ZooKeeper's Leader election mechanism is the core foundation of its distributed coordination capabilities. Through the detailed analysis in this article, from the underlying architecture to specific election scenarios, we have gained a comprehensive understanding of how ZooKeeper's election mechanism operates.

### 5.1 Classification of Core Election Scenarios

Based on the detailed analysis in the preceding chapters, the various ZooKeeper election scenarios can be summarized as follows:

| Scenario Type | Specific Scenario | Main Characteristics | Key Mechanisms |
|----------|----------|----------|----------|
| **Normal scenario** | Initial startup election | All nodes start simultaneously; election follows myid priority | myid comparison, majority confirmation |
| **Failure scenario** | Leader failure | Followers detect disconnection from the Leader and re-elect | Heartbeat detection, state transitions |
| **Failure scenario** | Follower failure | Does not affect the Leader's position; rejoins after recovery | Data synchronization, state recovery |
| **Network scenario** | Network partition | The cluster is divided; only the majority partition can provide service | Majority mechanism, partition detection |
| **Network scenario** | Network recovery | Partitions merge; Leader conflicts are resolved | Epoch comparison, data synchronization |

### 5.2 Election Decision Factors and Priorities

The decision factors in ZooKeeper's election process are ranked by priority [1,6]:

1. **electionEpoch (election round)**: Highest priority; ensures the temporal ordering of elections.
2. **peerEpoch (data version)**: Ensures data consistency.
3. **zxid (transaction ID)**: Guarantees data integrity by selecting the node with the most recent data.
4. **myid (node ID)**: Final deciding factor; ensures deterministic election results.

**Application scenarios:**

- **Cluster startup**: Relies primarily on myid (when data is identical).
- **Failure recovery**: Relies primarily on zxid (to select the node with the most recent data).
- **Network partition**: Relies on the majority principle and peerEpoch.

### 5.3 Key Learning Points

**Core characteristics of the election mechanism:**

1. **Majority principle**: Ensures cluster consistency and availability and prevents split-brain problems [3,4].
2. **Data priority**: Prioritizes the node with the most recent data as Leader [1,2].
3. **Automatic recovery**: Failure detection and recovery capabilities without manual intervention [1,6].
4. **State consistency**: All nodes eventually reach a consistent cluster state [2,3].

**Points to understand:**

- Elections are not random; they follow explicit priority rules.
- The majority mechanism prevents split-brain problems.
- The election process ensures data consistency and integrity.

---

## References

[1] Hunt, P., Konar, M., Junqueira, F. P., & Reed, B. (2010). ZooKeeper: Wait-free coordination for Internet-scale systems. *Proceedings of the 2010 USENIX Annual Technical Conference (USENIX ATC '10)*, 145-158. USENIX Association.

[2] Junqueira, F. P., Reed, B. C., & Serafini, M. (2011). Zab: High-performance broadcast for primary-backup systems. *Proceedings of the 2011 IEEE/IFIP 41st International Conference on Dependable Systems & Networks (DSN)*, 245-256. IEEE.

[3] Reed, B., & Junqueira, F. P. (2008). A simple totally ordered broadcast protocol. *Proceedings of the 2nd Workshop on Large-Scale Distributed Systems and Middleware*, 1-6. ACM.

[4] Lamport, L. (1998). The part-time parliament. *ACM Transactions on Computer Systems*, 16(2), 133-169.

[5] Ongaro, D., & Ousterhout, J. (2014). In search of an understandable consensus algorithm. *Proceedings of the 2014 USENIX Annual Technical Conference (USENIX ATC '14)*, 305-319. USENIX Association.

[6] Junqueira, F., & Reed, B. (2013). *ZooKeeper: Distributed Process Coordination*. O'Reilly Media.

[7] Ni, Chao. (2015). *From Paxos to ZooKeeper: Principles and Practice of Distributed Consistency*. Publishing House of Electronics Industry.

[8] Kleppmann, M. (2017). *Designing Data-Intensive Applications: The Big Ideas Behind Reliable, Scalable, and Maintainable Systems*. O'Reilly Media.

[9] Apache Software Foundation. (2024). Apache ZooKeeper Documentation. Retrieved from <https://zookeeper.apache.org/doc/current/>

[10] Apache Software Foundation. (2024). ZooKeeper Administrator's Guide. Retrieved from <https://zookeeper.apache.org/doc/current/zookeeperAdmin.html>

[11] Apache Software Foundation. (2024). ZooKeeper Internals. Retrieved from <https://zookeeper.apache.org/doc/current/zookeeperInternals.html>

[12] Apache Software Foundation. (2024). Apache ZooKeeper Wiki. Retrieved from <https://cwiki.apache.org/confluence/display/ZOOKEEPER/>

[13] Apache Software Foundation. (2024). ZooKeeper Source Code Repository. Retrieved from <https://github.com/apache/zookeeper>

[14] MIT EECS. (2024). 6.824: Distributed Systems Course Materials. Retrieved from <https://pdos.csail.mit.edu/6.824/>

---
