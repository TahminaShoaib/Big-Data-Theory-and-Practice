# State and Fault Tolerance: Intuitive Explanations and Illustrations

## 1. Why Are State and Fault Tolerance Necessary?

In stream processing, data arrives continuously. If a program simply performs an "input -> output" transformation (such as `map: x * 2`), it is **stateless**. If it crashes, it can simply be restarted, provided no data is lost.

However, most valuable computations are **stateful**:

- **Aggregation**: Calculate total transaction value over the past hour (requires remembering the current running sum).
- **Deduplication**: Check whether a user has already claimed a coupon (requires remembering the list of users who have claimed coupons).
- **Pattern recognition**: Detect three consecutive failed login attempts (requires remembering the current number of failures).

**Core challenge**:
If a machine loses power, the running sum, list, and count stored in memory are all lost. After restarting, computation begins again at zero, resulting in incorrect data.
**Fault tolerance** ensures that **even if a machine crashes, the results after restarting are identical to those obtained without a crash (Exactly-Once).**

---

## 2. What Is State?

### 2.1 Intuitive Analogies

- **Stateless**: Like a **calculator**. Enter `1+1`, and it displays `2`. It does not remember your previous calculation.
- **Stateful**: Like an **accounting ledger**. When you enter `+100`, it considers not only the new `100` but also the existing `50`, calculates `150`, and updates the ledger. This ledger is the **State**.

### 2.2 Two Core State Types

| **State Type** | **Intuitive Explanation** | **Typical Scenario** |
| :---------------------------- | :--------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| **Keyed State** | **A separate diary for each person**. Zhang San's data is looked up only in Zhang San's diary, and Li Si's data in Li Si's diary. | Cumulative user spending, inventory for a specific product. |
| **Operator State** | **A task-specific memorandum**. Bound to a particular computing task. In the case of **broadcast state**, it is visible to everyone like a **classroom blackboard**. | Kafka consumer offsets: each consumer task records its own consumption position in its partitions. |

---

## 3. Checkpoint: Saving the System's Progress

To protect against crashes, we need to periodically save the state in memory to disk (distributed storage, such as HDFS/S3). This process is called **Checkpointing**.

### 3.1 Core Challenge: The Stream Cannot Be Stopped

We cannot pause the entire system to take a snapshot because data arrives continuously. Flink uses a variant of the **Chandy-Lamport algorithm** (barrier alignment) to take snapshots while the system is running.

### 3.2 Illustration of the Barrier Mechanism

Imagine a river (the data stream) into which we place red buoys (**Barriers**).

**Step 1: Barrier Injection**
The source operator emits a barrier (for example, ID=5). Data before the barrier belongs to **Snapshot 5**, while data after it belongs to **Snapshot 6**.

```text
Data stream:  [D1] [D2] [Barrier-5] [D3] [D4] --->
```

**Step 2: The Operator Receives the Barrier**
When an operator receives Barrier-5:

1. **Pause processing**: Temporarily stop processing [D3] after the barrier.
2. **Take a snapshot**: Asynchronously write the current state (for example, `sum=100`) to persistent storage.
3. **Forward**: Send Barrier-5 downstream.
4. **Resume**: Continue processing [D3].

**Step 3: Multi-Stream Alignment**
If an operator has two input streams (Input A, Input B):

- Barrier-5 arrives on Input A, but has not yet arrived on Input B.
- The operator must **wait** for Barrier-5 on Input B. During this period, new data [D3] on Input A must be buffered rather than processed; otherwise, it would be mixed into Snapshot 5.
- Once both barriers have arrived, take the snapshot and forward the barrier downstream.

> **The key to Exactly-Once**: Barrier alignment ensures that the state in Snapshot 5 includes precisely the effects of all data preceding Barrier-5 and **excludes** the effects of any data following Barrier-5.

---

## 4. Failure Recovery: Rewind & Replay

When a node crashes:

1. **Stop**: The entire job stops.
2. **Rewind**: Locate the most recent successful checkpoint (for example, Snapshot 5).
   - The source resets the Kafka offset to the position recorded in Snapshot 5.
   - Each operator resets its state to the value recorded in Snapshot 5 (for example, `sum=100`).
3. **Replay**: The source rereads data from the offset position.
   - [D3], [D4] are sent again.
   - Operators recompute the results.
   - **Result**: The final state is exactly the same as it would have been without the failure.

---

## 5. End-to-End Exactly-Once Consistency

The checkpoint mechanism can guarantee exactly-once semantics only for Flink's **internal state**. However, for **external output** (such as writing to MySQL or Kafka), replay during failure recovery causes data to be sent again, potentially producing **duplicate data** in the external system (thus satisfying only at-least-once semantics).

**Solution: Two-Phase Commit (2PC)**:

This requires coordination between Flink and the external system (sink).

- **Output (Sink)**: Use two-phase commit or idempotency/deduplication mechanisms to ensure that externally visible results are neither duplicated nor missing.
  > **Note**: For external systems supporting transactions (such as Kafka), downstream consumers must configure `isolation.level = read_committed` to avoid seeing "Pending" data.

### 5.1 Workflow Demonstration

**Phase 1: Pre-Commit**:

- Flink begins Checkpoint-5.
- The sink operator writes the current results to the external system but marks them as **"Pending"** or opens a **transaction**.
- _Although the external system has received the data, it is not visible to users (it cannot be read)._

**Phase 2: Commit**:

- Flink's JobManager confirms that all operators have completed Checkpoint-5.
- The JobManager tells the sink: "Checkpoint-5 succeeded; commit the transaction!"
- The sink sends a **Commit** instruction to the external system.
- _The external system changes the previous "Pending" data to "Visible", and the transaction ends._

**What if a crash occurs during the process?**

- If the crash occurs before Phase 2, Checkpoint-5 fails.
- During recovery, Flink rolls back to Checkpoint-4.
- The "Pending" transaction in the external system is discarded due to a timeout or rollback instruction.
- Data is recomputed and a new transaction is initiated. **The external system always sees only one successfully committed copy of the data.**

---

## 6. Summary

| Concept | Core Function | Intuitive Analogy |
| :------------- | :------------- | :----------------------------- |
| **State** | Remember historical information | Accounting ledger |
| **Checkpoint** | Internal state fault tolerance | Saving a game (Save Game) |
| **Barrier** | Signal coordinating snapshots | Red buoys in a river |
| **2PC** | External output fault tolerance | Signing for a delivery (sign only after confirming everything is correct) |

## 7. References

[1] Apache Flink. "State Backends." Flink Documentation. [Online]. Available: https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/state_backends/

[2] Carbone, P., et al. "Apache Flink™: Stream and Batch Processing in a Single Engine." _Bulletin of the IEEE Computer Society Technical Committee on Data Engineering_, vol. 36, no. 4, 2015.
