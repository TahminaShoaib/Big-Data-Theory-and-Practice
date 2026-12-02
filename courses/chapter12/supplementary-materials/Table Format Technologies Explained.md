# In-Depth Analysis of Table Formats: Principles, Architecture, and Technical Details

Table formats are the foundation of lakehouse architecture. This article explores the technical details of how a table format constructs tables on top of object storage with ACID transactions, snapshot isolation, and high-performance querying capabilities. We use **Apache Iceberg**, with its particularly clear architecture, as the example for in-depth analysis.

## 1. Limitations: Why Hive Tables Struggle on Object Storage

Before examining table formats, we need to understand the key technical bottlenecks encountered by traditional Hive tables on object storage such as S3 / OSS.

### 1.1 The Performance Black Hole of Directory Listing

Hive table data management is based on the **file system directory structure**.
For example, consider the query `SELECT * FROM logs WHERE dt='2023-12-01'`:

1. Hive Metastore locates the partition directory `s3://bucket/logs/dt=2023-12-01/`.
2. The engine (Spark/Presto) must call the `ListObjects` interface to enumerate all files in that directory.

**Technical details**:

- S3's `ListObjects` is paginated (typically 1,000 keys per page) and has relatively high latency.
- If a partition contains 100,000 small files, listing alone can take several seconds or even tens of seconds.
- **O(N) complexity**: Query latency is proportional to the number of files and cannot scale with cluster size.

### 1.2 Lack of Atomicity

Object storage generally guarantees atomicity only for writes to an **individual file**, not for **directory-level** operations (although modern S3 provides strong consistency, rename operations remain expensive or unsupported).

- **Scenario**: A Spark task is writing data to a directory and fails.
- **Consequence**: Some "dirty files" may remain in the directory. If a downstream task performs listing at this point, it will read incomplete data, resulting in data inconsistency.

---

## 2. Core Solution: From Directory Scanning to Explicit Tracking

The fundamental idea of table formats is straightforward: **never list the directory; instead, maintain a manifest recording all valid files.**

> **Essence of a table format** = **Metadata Files** + **Protocol (operation protocol)**

When a query occurs:

1. Read the **metadata files** to directly obtain the list of paths to all valid data files.
2. Use the statistics in the metadata (Min/Max) to filter out files that do not need to be read (Data Skipping).
3. The engine reads data files directly by their paths, **completely bypassing directory listing**.

---

## 3. Technical Deep Dive: Iceberg's Three-Layer Metadata Architecture

The elegance of Apache Iceberg's design lies in its clear **three-layer metadata tree**. Understanding this structure means understanding half of the lakehouse.

### 3.1 Architecture Illustration (Logical View)

```mermaid
graph TD
    A[Catalog Pointer] --> B[metadata.json (Table-level metadata)]
    B --> C[Manifest List (Snapshot manifest list)]
    C --> D[Manifest File (Data manifest file)]
    D --> E[Parquet/ORC Data Files (Actual data)]
```

### 3.2 Layer-by-Layer Breakdown

#### First Layer: Metadata File (`v1.metadata.json`)

This is the "brain" of the table, storing its global information.

- **Contents**:
  - Table Schema (column definitions, types, IDs)
  - Partition Spec (partitioning strategy)
  - **Snapshot list**: Records all historical snapshots of the table (v1, v2, v3...), together with the current pointer `current-snapshot-id`.
- **Function**: Tells the engine which snapshot is currently the latest.

#### Second Layer: Manifest List (`snap-123.avro`)

This is the "directory" of a particular snapshot.

- **Contents**: Contains the paths of a group of **Manifest Files**.
- **Key technical point**: Stores **partition range statistics** (Partition Stats) for each Manifest File.
- **Function**: Query optimization. For example, for the query `dt='2023'`, if the engine checks the Manifest List and finds a Manifest File containing only data for `dt='2022'`, it discards that Manifest File without reading it.

#### Third Layer: Manifest File (`123-m0.avro`)

This is the lowest-level "file manifest".

- **Contents**: Records specific **data file paths** (`s3://.../data.parquet`).
- **Key technical point**: Stores **column-level statistics** for each data file (Column bounds: min/max values, null counts).
- **Function**: File-level filtering. For example, for the query `id > 100`, a Parquet file with `min_id = 200` must be read; if `max_id = 50`, the file is skipped.

---

## 4. Dynamic Walkthrough: Internal Workflow of an INSERT Operation

Suppose we execute `INSERT INTO t1 VALUES (1, 'a')`. How does the table format guarantee ACID?

### Step 1: Write Data (Data Phase)

The Spark Executor writes data to a new Parquet file: `s3://bucket/data/file_x.parquet`.
_Note: At this point, the file is **invisible** to users because the metadata does not yet reference it._

### Step 2: Write Metadata (Metadata Phase)

1. **Generate a Manifest File**: Create a new `manifest_x.avro` containing the path and statistics of `file_x.parquet`.
2. **Generate a Manifest List**: Create a new `snap-new.avro` containing the old Manifest Files + the new `manifest_x.avro`.
3. **Generate a Metadata File**: Read the old `v1.metadata.json`, create a new `v2.metadata.json`, and set `current-snapshot-id` to reference `snap-new`.

### Step 3: Atomic Commit (Commit Phase)

This is the most critical step.

- The client sends a request to the catalog (such as Hive Metastore or Nessie): "Please update the metadata pointer for table `t1` from `v1.metadata.json` to `v2.metadata.json`."
- **CAS (Compare-And-Swap)**: If someone else has already updated it to v2, this commit fails (retry using optimistic locking).
- Once the pointer has been successfully updated, the new data immediately becomes visible to all users.

---

## 5. Advanced Mechanisms: Implementing Row-Level Updates and Deletes

Another major selling point of the lakehouse is its support for `UPDATE` and `DELETE` operations. There are two main strategies for implementing these operations on immutable object storage: **Copy-On-Write (COW)** and **Merge-On-Read (MOR)**. This is a key point for demonstrating technical depth in the presentation.

### 5.1 Copy-On-Write (COW)

- **Principle**: When updating a row in file A, the entire file A must be rewritten, generating a new file A' (containing the updated row) and marking file A as deleted.
- **Advantages**: Extremely high read performance (because no merge is needed during reads), suitable for read-heavy, write-light scenarios.
- **Disadvantages**: Severe write amplification. Modifying a single row may require rewriting a 1 GB file.

### 5.2 Merge-On-Read (MOR)

- **Principle**:
  - **Data File**: Stores base data.
  - **Delete File**: Records which rows have been deleted or updated.
  - During writes: Only append to a Delete File or Delta File, achieving very high write speed.
  - During reads: The engine must merge the Data File and Delete File in real time to filter out deleted data.
- **Key technical details (Iceberg V2 Format)**:
  - **Positional Delete Files**: Record the `(file_path, row_position)` of deleted rows.
  - **Equality Delete Files**: Record the primary key values of deleted rows `(id=100)`.
- **Advantages**: Extremely fast writes, suitable for high-frequency streaming updates.
- **Disadvantages**: Merge overhead during reads; periodic compaction is necessary to convert to a COW state.

---

## 6. Concurrency Control: Preventing Conflicts Between Concurrent Modifications

The presentation can illustrate concurrent writes by multiple users to explain how table formats resolve conflicts.

### 6.1 Optimistic Concurrency Control

Both Iceberg and Delta Lake employ optimistic locking mechanisms:

1. **Assumption**: User A and User B simultaneously make changes based on snapshot v1.
2. **Commit**:
   - User A finishes first and updates the current snapshot to v2 (based on v1).
   - User B finishes later and attempts to update the current snapshot to v3 (based on v1).
3. **Conflict detection**:
   - The catalog discovers that the current latest snapshot is v2, whereas User B made modifications based on v1.
   - **Check**: Do the data files modified by User B overlap with those modified by User A?
   - **No overlap**: User B's commit is rebased on v2, generating v3 (Rebase), and succeeds.
   - **Overlap**: An exception is thrown, User B's task fails, and it is retried.

---

## 7. Principles Behind Key Features

### 7.1 Time Travel

- **Principle**: The `metadata.json` retains the list `Snapshots: [v1, v2, v3]`.
- **Operation**: The user executes `SELECT * FROM t1 FOR SYSTEM_VERSION AS OF v1`.
- **Implementation**: The engine directly reads the Manifest List corresponding to v1, ignoring files from v2 and v3. This is like pressing an "undo" button and returning to the past.

### 7.2 Schema Evolution

- **Limitation**: In Hive, renaming the column `name` to `user_name` makes the `name` column in old Parquet files unreadable (because matching is based on names).
- **Iceberg's solution**: **Binding by ID rather than by name**.
  - When the table is created, the `name` column is assigned a unique ID = 1.
  - When renamed to `user_name`, the metadata records that "the column with ID=1 is now called user_name".
  - When reading old files, the engine looks for data with "ID=1" and can still read the contents even if the column is called `name` in the file.
  - **Conclusion**: Supports Add, Drop, Rename, and Reorder column operations without side effects.

### 7.3 Hidden Partitioning

- **Limitation**: In Hive, timestamps generally must be manually converted to a string such as `dt='2023-12-01'` for partition filtering. Users must filter on this field in their SQL; otherwise, a full table scan occurs.
- **Iceberg's solution**:
  - Define the partitioning strategy as `Partition by day(timestamp_col)`.
  - The user queries `WHERE timestamp_col = '2023-12-01 10:00:00'`.
  - Iceberg automatically derives that the partition to scan is `2023-12-01`. The user need not worry whether the underlying data is partitioned by day, month, or year.

---

- **Comparison table**: List the advantages and disadvantages of COW and MOR (using the content in Section 5).
- **Scenario recommendations**:
  - Offline T+1 reporting -> COW (fast reads).
  - Real-time CDC ingestion into the lake -> MOR (fast writes).
