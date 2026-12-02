# LSM Tree vs B+ Tree: The Ultimate Comparison of Write and Read Optimization

## Reading Guide

Before studying the **LSM Tree (Log-Structured Merge Tree)**, the core storage engine of HBase, many students wonder: _"Do I need to review B+ trees first?"_

The answer is: **Absolutely.**

The LSM Tree did not emerge out of nowhere. It was designed to address the physical bottlenecks of B+ trees in **large-scale write workloads**. Without understanding how a B+ tree works, you cannot fully appreciate what an LSM Tree optimizes or the trade-offs involved.

By comparing these two representative storage engines, this article explains a fundamental trade-off in distributed database design: **Read-Optimized vs Write-Optimized**.

## Learning Objectives

- Understand the performance gap between **random I/O** and **sequential I/O** (a difference of more than 100 times).
- Understand why the B+ tree's in-place update model limits write throughput.
- Understand how the LSM Tree's out-of-place (append-only) update model dramatically improves write performance.
- Understand the cost of an LSM Tree: **Read Amplification**.

---

## I. B+ Trees: The Mainstream Choice for Traditional Databases (Read-Optimized)

### 1. Core Idea: Ordering and In-Place Updates

B+ trees are the default choice in traditional relational databases such as MySQL and Oracle. To better understand their limitations, we first need to examine their internal structure.

#### (1) Anatomy of a B+ Tree

Imagine a highly balanced, "wide" tree (usually only 3–4 levels deep), with all its data stored in the **leaf nodes** at the lowest level:

```text
          [ Root: Index ]
          /             \
 [Internal node]     [Internal node]
    /       \          /       \
 [Leaf]   [Leaf] -> [Leaf]   [Leaf]
 (Data)   (Data)    (Data)   (Data)
```

- **Index nodes (root/internal)**: Store only keys and pointers for rapid navigation.
- **Leaf nodes**: Store complete row data.
- **Linked-list connections**: All leaf nodes are connected by pointers into a doubly linked list. This makes range queries (for example, `SELECT * FROM table WHERE id > 100`) very fast, because the system only needs to locate the starting point and then follow the linked list.

#### (2) Maintenance Costs: Splitting and Balancing

To ensure fast queries (O(logN)), a B+ tree must remain **balanced** and **ordered** at all times.

**When inserting new data:**

1. **Ideal case**: The target leaf node still has free space. Insert the data directly while preserving its order.
2. **Unfavorable case (page split)**: The target leaf node is full!
   - The node must be split into two.
   - This may also fill the parent node, requiring it to be split.
   - In the worst case, the splits propagate to the root, causing substantial structural changes throughout the tree.

**Update method**: **In-Place Update**.

- When modifying the record with ID=100, the database locates its exact position (page) on disk and directly modifies the contents at that location.

### 2. The B+ Tree Write Bottleneck: Random Writes

Imagine that the system is inserting data into a database with high concurrency: ID=1, ID=10000, ID=50, ID=999...

Because a B+ tree must maintain the **physical ordering** of its data, these records are inserted into different disk pages. This results in substantial **random disk I/O**.

> **Physical fact**: Moving the disk head (seeking) is very slow.
>
> - Random writes on a mechanical hard drive: approximately 100–200 IOPS (only a few hundred writes per second).
> - Sequential writes on a mechanical hard drive: approximately 100 MB/s (equivalent to tens of thousands of small writes per second).

**Conclusion**: Under extremely high write concurrency, the B+ tree becomes a system bottleneck due to numerous disk seeks. This is why MySQL often requires database and table sharding for massive write workloads.

---

## II. LSM Trees: The Challenger of the Big Data Era (Write-Optimized)

### 1. Core Idea: Sequential Appends and Deferred Merging

The LSM Tree (at the core of HBase, Cassandra, and RocksDB) was originally designed to **avoid random writes**.

Its logic is straightforward and effective:
**Instead of directly modifying data on disk during a write, the system first writes to memory.**

1. **Memory buffer (MemStore)**: Data is first written to memory and sorted there (typically using a SkipList).
2. **Sequential flush**: When memory becomes full, the data is **written sequentially** to disk, generating a new, immutable file (SSTable).
3. **Logging for durability (WAL)**: To prevent data loss during a power failure, a log entry is sequentially appended to disk when data is written to memory (Write Ahead Log).

**Key characteristics:**

- **No in-place modification**: When modifying ID=100, the system simply writes an entry "ID=100, NewValue" into a new file.
- **Data deletion**: When deleting data, the system writes a tombstone marker "ID=100, Deleted".
- **All writes are sequential**: Whether writing the WAL or flushing an SSTable, the disk head moves sequentially, avoiding random seeks.

This approach is called an **Out-of-Place Update**.

### 2. Why Are Writes Fast?

Because all random writes are converted into **memory writes + sequential disk writes**.
Sequential write performance is typically **more than 100 times** that of random writes. This is the physical basis for HBase's ability to handle millions of writes per second.

---

## III. The Ultimate Trade-Off: There Is No Free Lunch

If LSM Trees write so quickly, why does MySQL not switch to them? Because the LSM Tree **shifts write overhead to the read phase**.

### 1. Read Performance Comparison

- **B+ Tree (fast reads)**:

  - Data is strictly ordered and unique.
  - To find ID=100, the index can directly locate the latest value with very few disk I/O operations (usually 1–3).
  - Low **Read Amplification**.

- **LSM Tree (slow reads)**:
  - Data is distributed across multiple files (MemStore, L0 SSTable, L1 SSTable...).
  - ID=100 may exist in an older file, subsequently have been modified, and most recently have been marked as deleted.
  - To obtain its latest state, the system may need to **search multiple files** and merge the results.
  - High **Read Amplification**.

### 2. How Can Slow Reads Be Addressed?

This is precisely what we discussed in "From Four Billion Integers to HBase":

- **Bloom Filter**: Quickly determine whether a particular file contains a given key; if not, skip reading it.
- **Compaction**: Continuously merge small files into larger files in the background, remove old data and tombstones, and restore data ordering.

---

## IV. Summary: How to Choose?

| Dimension | B+ Tree (MySQL) | LSM Tree (HBase) |
| :----------- | :--------------------- | :------------------------------------ |
| **Design objective** | **Read-heavy, write-light** | **Write-heavy, read-light / massive writes** |
| **Write model** | In-place updates (In-Place) | Append-based updates (Out-of-Place) |
| **Disk I/O** | Random writes (slow) | Sequential writes (very fast) |
| **Read performance** | Very fast and stable (O(logN)) | Slower; depends on compaction and Bloom filters |
| **Application scenarios** | Transaction processing, strongly consistent queries | Logs, monitoring, large-scale historical data analysis |

**Answering your original question**:
Yes, understanding B+ trees helps you deeply appreciate the fundamental tension between **"Random vs Sequential"** access.
HBase chose the LSM Tree not because it is perfect, but because, in the specific arena of **large-scale data writes**, **sequential writing is the only rule for survival**.

---

### References

- Patrick O'Neil et al. "The Log-Structured Merge-Tree (LSM-Tree)." _Acta Informatica_, 1996.
- [MySQL InnoDB Storage Engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)
- [RocksDB Wiki: RUM Conjecture](https://github.com/facebook/rocksdb/wiki) (Read, Update, Memory - three-way trade-off)
