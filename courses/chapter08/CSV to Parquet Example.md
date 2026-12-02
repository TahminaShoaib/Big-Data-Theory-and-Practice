# Large-Scale Data Scenario: Correspondence Between Parquet Files and CSV Rows

## 1. Scenario Description

Suppose we have a CSV file containing **3 million rows** of user data. After converting it to Parquet format, we analyze the file organization and the correspondence between rows.

### 1.1 Data Scale

- **CSV file**: 3 million rows of user data
- **Size per row**: Approximately 200 bytes (containing 15 fields)
- **Total data volume**: Approximately 600 MB

### 1.2 Field Structure

```csv
user_id,name,age,city,department,salary,join_date,last_login,email,phone,status,level,projects,skills,performance_score
```

---

## 2. Parquet File Organization Strategies

### 2.1 Row Group Configuration

Parquet files divide data into multiple row groups according to configuration parameters:

**Typical configuration**:

- `parquet.block.size`: 128 MB (default)
- Target row group size: 100–200 MB
- Rows per row group: **500,000–1,000,000** (depending on the data compression ratio)

### 2.2 File Generation Results

For 3 million rows of data, Parquet typically generates the following:

#### Option A: Single File, Single Row Group

```text
3 million CSV rows → 1 Parquet file → 1 row group (containing 3 million rows)
```

- **File size**: Approximately 120–180 MB (compression ratio 4:1–5:1, using Snappy compression)
- **Row group size**: 120–180 MB
- **Applicable scenario**: Medium-scale data, where queries require full table scans

#### Option B: Single File, Multiple Row Groups

```text
3 million CSV rows → 1 Parquet file → 3 row groups (1 million rows each)
```

- **File size**: Approximately 120–180 MB
- **Row group 1**: 40–60 MB, 1 million rows
- **Row group 2**: 40–60 MB, 1 million rows
- **Row group 3**: 40–60 MB, 1 million rows
- **Applicable scenario**: Medium-scale data, supporting parallel queries

#### Option C: Multiple Files (Partitioned Storage)

```text
3 million CSV rows → 6 Parquet files → 1 row group per file (500,000 rows each)
```

- **Total file size**: Approximately 120–180 MB
- **File 1**: 20–30 MB, 500,000 rows (e.g., department=Technology)
- **File 2**: 20–30 MB, 500,000 rows (e.g., department=Sales)
- **File 3**: 20–30 MB, 500,000 rows (e.g., department=Marketing)
- **File 4**: 20–30 MB, 500,000 rows (e.g., department=Human Resources)
- **File 5**: 20–30 MB, 500,000 rows (e.g., department=Finance)
- **File 6**: 20–30 MB, 500,000 rows (e.g., department=Other)
- **Applicable scenario**: Large-scale data, with partition-based query optimization

---

## 3. Practical File Structure Examples

### 3.1 CSV File Structure (Row-Oriented Storage)

```text
CSV file (600MB)
├── Row 1: 1,Alice,25,Beijing,Technology,15000,...
├── Row 2: 2,Bob,30,Shanghai,Sales,12000,...
├── Row 3: 3,Charlie,28,Guangzhou,Marketing,13000,...
├── ...
└── Row 3000000: 3000000,Zoe,29,Chengdu,Human Resources,11000,...
```

### 3.2 Parquet File Structure (Column-Oriented Storage)

#### 3.2.1 Example of a Single File with 3 Row Groups

```text
Parquet file (150MB)
├── Magic Number: "PAR1"
├── Row Group 1 (50MB)
│   ├── Column Chunk: user_id [1-1000000]
│   ├── Column Chunk: name ["Alice", "Bob", ..., 1000000th name]
│   ├── Column Chunk: age [25, 30, 28, ..., 1000000th age]
│   ├── ... other 12 column chunks
│   └── Metadata: minimum, maximum, row count=1000000
├── Row Group 2 (50MB)
│   ├── Column Chunk: user_id [1000001-2000000]
│   ├── Column Chunk: name [1000001st name, ..., 2000000th name]
│   ├── Column Chunk: age [1000001st age, ..., 2000000th age]
│   ├── ... other 12 column chunks
│   └── Metadata: minimum, maximum, row count=1000000
├── Row Group 3 (50MB)
│   ├── Column Chunk: user_id [2000001-3000000]
│   ├── Column Chunk: name [2000001st name, ..., "Zoe"]
│   ├── Column Chunk: age [2000001st age, ..., 29]
│   ├── ... other 12 column chunks
│   └── Metadata: minimum, maximum, row count=1000000
└── Footer (metadata)
    ├── FileMetaData: total row count=3000000, version information, Schema
    ├── RowGroup metadata: offset, size, row count
    ├── Column metadata: statistics for each column
    └── Footer Length
```

#### 3.2.2 Example of Multiple Files with Partitioned Storage

```text
Directory: /data/users/
├── department=Technology/ (30MB)
│   └── part-00000.parquet (500,000 rows)
├── department=Sales/ (24MB)
│   └── part-00001.parquet (500,000 rows)
├── department=Marketing/ (20MB)
│   └── part-00002.parquet (500,000 rows)
├── department=Human Resources/ (26MB)
│   └── part-00003.parquet (500,000 rows)
├── department=Finance/ (22MB)
│   └── part-00004.parquet (500,000 rows)
└── department=Other/ (28MB)
    └── part-00005.parquet (500,000 rows)
```

---

## 4. Detailed Explanation of Row Correspondence

### 4.1 Physical Storage vs Logical Rows

Mapping between **CSV logical rows → Parquet physical storage**:

```text
CSV row number     Parquet location
--------------     ----------------
1-1000000          → Row Group 1, the first 1 million values of each column chunk
1000001-2000000    → Row Group 2, the middle 1 million values of each column chunk
2000001-3000000    → Row Group 3, the last 1 million values of each column chunk
```

### 4.2 Advantages of Columnar Storage

#### 4.2.1 Query Scenario: Calculating Average Salary

**CSV approach**:

```python
# Read 600MB of data and parse all fields
with open('users.csv') as f:
    salaries = []
    for line in f:
        columns = line.split(',')
        salaries.append(float(columns[5]))  # Salary is in the sixth column
    avg_salary = sum(salaries) / len(salaries)
```

- **I/O**: 600 MB
- **CPU**: Parse 15 fields × 3 million rows

**Parquet approach**:

```python
# Read only data from the salary column
import pyarrow.parquet as pq
table = pq.read_table('users.parquet', columns=['salary'])
avg_salary = table['salary'].to_pandas().mean()
```

- **I/O**: Approximately 12 MB (read only the salary column, after compression)
- **CPU**: Process only data in the salary column

---

## 5. Performance Comparison

### 5.1 Storage Efficiency

| **Metric** | **CSV** | **Parquet** | **Advantage** |
| ------------ | ------- | ----------- | ---------- |
| File size | 600 MB | 150 MB | 4:1 compression ratio |
| Reading 1000 rows | 600 KB | 150 KB | 4 times faster |
| Single-column query | 600 MB | 12 MB | 50 times faster |

### 5.2 Query Performance

| **Query Type** | **CSV Time** | **Parquet Time** | **Speedup** |
| ------------ | ------------ | ---------------- | ---------- |
| Full table scan | 6.0s | 2.4s | 2.5x |
| Single-column aggregation | 6.0s | 0.3s | 20x |
| Conditional query | 6.0s | 0.9s | 6.7x |

---

## 6. Configuration Recommendations

### 6.1 Row Group Size Optimization

```python
# Spark configuration example
spark.conf.set("parquet.block.size", 134217728)  # 128MB
spark.conf.set("parquet.page.size", 1048576)     # 1MB
spark.conf.set("parquet.dictionary.page.size", 8388608)  # 8MB

# Control the number of rows per row group
df.repartition(6)  # Generate six files, each with approximately 500,000 rows
```

### 6.2 Partitioning Strategy

```python
# Partition by department
df.write.partitionBy("department").parquet("/output/users")

# Partition by time
df.write.partitionBy("year", "month").parquet("/output/users")
```

---

## 7. Summary

For a typical scenario involving 3 million rows of data:

1. **Number of files**: Typically 1–6 Parquet files are generated
2. **Number of row groups**: 1–3 row groups per file
3. **Row distribution**: Each row group contains 500,000–1,000,000 rows
4. **Storage savings**: 4:1 compression ratio, 600MB → 150MB
5. **Query advantage**: Column pruning makes single-column queries 20–50 times faster

Through intelligent file organization, row group division, and column pruning techniques, Parquet's columnar storage design provides significant performance and storage advantages in big data scenarios.
