# Parquet Practical Exercises Project

This practical project is specifically designed for learning the Parquet file format. Progressive exercises help learners master the core features and best practices of columnar storage.

## 1. Project Features

- **Progressive learning**: A complete learning path from basic operations to advanced features
- **Performance comparison**: Intuitive performance testing and visual analysis
- **Practical utilities**: A complete toolkit for data generation, analysis, and testing
- **Practical applications**: Exercise cases closely aligned with real-world scenarios

## 2. Environment Requirements

- Python 3.8+
- At least 2GB of available memory
- 500MB of available disk space

---

## 3. Quick Start

### 3.1 Environment Preparation

```bash
# Create a virtual environment
python3 -m venv venv

# Activate the virtual environment
source venv/bin/activate  # Linux/macOS
# Or venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt
```

### 3.2 Verify the Installation

```bash
python -c "import pandas, pyarrow; print('Installation successful!')"
```

### 3.3 Run the Exercises

#### 3.3.1 Interactive Mode (Recommended)

```bash
python main.py --interactive
```

#### 3.3.2 Command-Line Mode (Following the Section Order of Parquet Practical Exercises.md)

```bash
# View help
python main.py --help

# 2.1 Basic exercise: Parquet file reading and writing (corresponds to Section 2.1 of the document)
python main.py --exercise basic --records 100000

# 2.2 Intermediate exercise: Compression algorithm comparison (corresponds to Section 2.2 of the document)
python main.py --exercise compression --records 50000

# 2.3 Expert exercise: Query optimization (corresponds to Section 2.3 of the document)
python main.py --exercise query --records 100000

# 2.4 Expert exercise: Partitioned storage (corresponds to Section 2.4 of the document)
python main.py --exercise partition --records 100000

# 2.5 Challenge exercise: Nested data structures (corresponds to Section 2.5 of the document)
python main.py --exercise advanced --records 1000

# Run all exercises (complete learning path)
python main.py --exercise all --records 50000
```

---

## 4. Learning Path and Guide

This project fully complements the [Parquet Practical Exercises](Parquet%20Practical%20Exercises.md) document, providing a progressive Parquet learning experience.

### 4.1 Correspondence Between Documentation and Project

| Exercise Module | Corresponding Document Section | Learning Focus | Recommended Record Count |
| ----------------------- | ------------ | -------------------------- | ---------- |
| `basic.py` | 2.1 Basic exercise | Basic Parquet reading and writing, performance comparison | 100,000 |
| `compression.py` | 2.2 Intermediate exercise | Compression algorithm comparison, performance trade-offs | 50,000 |
| `query_optimization.py` | 2.3 Expert exercise | Query optimization techniques, performance improvement | 100,000 |
| `partitioning.py` | 2.4 Expert exercise | Partitioned storage, query optimization | 100,000 |
| `advanced.py` | 2.5 Challenge exercise | Nested data structures, complex schemas | 1,000 |

### 4.2 Learning Roadmap

It is recommended that you complete the exercises in the following order. Each exercise corresponds to a section of the document:

1. **Basic exercise** (Section 2.1 of the document)

   ```bash
   python main.py --exercise basic --records 100000
   ```

   - Learning objective: Master basic Parquet file reading and writing operations.
   - Key learning points: File size comparison, compression effectiveness analysis, and data integrity verification.

2. **Compression algorithm exercise** (Section 2.2 of the document)

   ```bash
   python main.py --exercise compression --records 50000
   ```

   - Learning objective: Compare the performance characteristics of different compression algorithms.
   - Key learning points: Comparison of SNAPPY, GZIP, LZ4, and BROTLI algorithms.

3. **Query optimization exercise** (Section 2.3 of the document)

   ```bash
   python main.py --exercise query --records 100000
   ```

   - Learning objective: Master projection pushdown and predicate pushdown techniques.
   - Key learning points: Query performance optimization and combined optimization strategies.

4. **Partitioned storage exercise** (Section 2.4 of the document)

   ```bash
   python main.py --exercise partition --records 100000
   ```

   - Learning objective: Learn the implementation and advantages of partitioned storage.
   - Key learning points: Partition pruning and query performance improvement.

5. **Advanced features exercise** (Section 2.5 of the document)

   ```bash
   python main.py --exercise advanced --records 1000
   ```

   - Learning objective: Process nested data structures and complex schemas.
   - Key learning points: Nested data processing and schema definition.

### 4.3 Learning Recommendations

1. **Progress gradually**: Complete the exercises in the order of the document's sections, from basic to advanced.
2. **Combine theory with practice**: Read the theoretical portion of the document before running the corresponding exercise code.
3. **Analyze results**: Carefully analyze the output of each exercise to understand the reasons for performance differences.
4. **Adjust parameters**: Experiment with changing parameters such as the number of records and compression algorithms, and observe the resulting performance changes.

### 4.4 Expected Learning Outcomes

After completing all exercises, you will be able to:

- ✅ Understand the principles and advantages of Parquet columnar storage
- ✅ Master basic Parquet file reading and writing operations
- ✅ Select appropriate compression algorithms to optimize storage performance
- ✅ Apply query optimization techniques to improve query performance
- ✅ Implement partitioned storage to optimize big data queries
- ✅ Process complex nested data structures

### 4.5 Explanation of Code Implementation

#### 4.5.1 Key Code Points for the Basic Exercise

```python
# Core code example: data generation and format conversion
df.to_csv('user_data.csv', index=False)  # CSV format
df.to_parquet('user_data.parquet', engine='pyarrow')  # Parquet format

# Key metrics for performance comparison
csv_size = os.path.getsize('user_data.csv') / (1024 * 1024)  # MB
parquet_size = os.path.getsize('user_data.parquet') / (1024 * 1024)  # MB
compression_ratio = csv_size / parquet_size  # Compression ratio
```

**Key technical points**: Use the `pyarrow` engine to ensure optimal performance, and calculate file sizes and compression ratios accurately.

#### 4.5.2 Key Code Points for the Compression Algorithm Exercise

```python
# Test different compression algorithms
compression_algorithms = ['snappy', 'gzip', 'lz4', 'brotli']
for algorithm in compression_algorithms:
    df.to_parquet(f'user_data_{algorithm}.parquet',
                  compression=algorithm, engine='pyarrow')

# Record performance metrics
results[algorithm] = {
    'size_mb': file_size,
    'write_time': write_time,
    'read_time': read_time
}
```

**Key technical points**: Use a consistent testing environment to ensure a fair comparison of algorithms and record comprehensive performance metrics.

#### 4.5.3 Key Code Points for the Query Optimization Exercise

```python
# Projection pushdown example: read only the required columns
columns_to_read = ['user_id', 'username', 'city']
df_selected = pd.read_parquet('user_data.parquet', columns=columns_to_read)

# Predicate pushdown example: push down filtering conditions
df_filtered = pd.read_parquet('user_data.parquet',
                             filters=[('city', '=', '\u5317\u4eac'), ('age', '>', 30)])
```

**Key technical points**: Leverage Parquet's columnar storage characteristics to reduce I/O and the volume of data transferred.

#### 4.5.4 Key Code Points for the Partitioning Exercise

```python
# Partition storage by city
df.to_parquet('partitioned_data', partition_cols=['city'], engine='pyarrow')

# Partition query: read only data for Beijing
df_beijing = pd.read_parquet('partitioned_data/city=\u5317\u4eac')

# Partition filtering query
df_filtered = pd.read_parquet('partitioned_data',
                             filters=[('city', '=', '\u5317\u4eac')])
```

**Key technical points**: The partition directory structure follows the `column=value` format, supporting efficient partition pruning.

#### 4.5.5 Key Code Points for the Advanced Features Exercise

```python
# Define a nested data structure
import pyarrow as pa
schema = pa.schema([
    ('user_id', pa.int64()),
    ('contacts', pa.list_(pa.struct([
        ('type', pa.string()),
        ('value', pa.string())
    ])))
])

# Write complex data
table = pa.Table.from_pandas(df, schema=schema)
pa.parquet.write_table(table, 'nested_data.parquet')
```

**Key technical points**: Use a PyArrow schema to explicitly define complex data types and ensure data consistency.

### 4.6 Further Learning

After completing the basic exercises, you can explore:

- **Integration with Apache Spark**: Use PySpark to process large-scale Parquet data
- **Data lake practice**: Integrate with Delta Lake or Apache Iceberg
- **Cloud storage integration**: Store Parquet files in cloud storage services
- **Real-time data processing**: Integrate with Apache Kafka to implement real-time data storage

---

## 5. Project Structure

```bash
parquet-practice-project/
├── src/parquet_practice/          # Core code modules
│   ├── cli/                       # Command-line interface
│   │   ├── main.py               # Main program entry point
│   │   └── performance.py        # Performance testing utility
│   ├── exercises/                 # Exercise modules
│   │   ├── basic.py              # Basic exercise
│   │   ├── compression.py        # Compression algorithm exercise
│   │   ├── query_optimization.py # Query optimization exercise
│   │   ├── partitioning.py       # Partitioning exercise
│   │   └── advanced.py           # Advanced features exercise
│   ├── utils.py                  # Utility functions
│   └── __init__.py              # Package initialization

├── tests/                        # Test files
│   ├── unit/                     # Unit tests
│   │   └── test_basic.py         # Basic functionality tests
│   ├── integration/              # Integration tests
│   │   └── test_comprehensive.py  # Comprehensive tests
│   └── __init__.py              # Test package initialization
├── output/                      # Unified output directory
│   ├── reports/                # Performance report directory (stores chart files)
│   └── *.json                  # Exercise result JSON files (stored directly in the output root)
├── docs/                         # Documentation directory
├── pyproject.toml               # Project configuration
├── pytest.ini                   # Test configuration
├── requirements.txt             # Dependencies file
└── Makefile                     # Build tool
```

---

## 6. Output Files

Exercise results are saved in the `output/` directory:

### 6.1 JSON Result Files

- `basic_exercise_results.json` - Basic exercise results (CSV vs Parquet performance comparison)
- `compression_results.json` - Compression algorithm comparison results (SNAPPY, GZIP, LZ4, BROTLI)
- `query_optimization_results.json` - Query optimization results (projection pushdown, predicate pushdown)
- `partitioning_results.json` - Partitioned storage results (partition pruning, performance analysis)
- `advanced_results.json` - Advanced features results (nested data structure processing)

### 6.2 Visualization Charts

- `compression_comparison.png` - Compression algorithm performance comparison chart
- `reports/performance_comparison.png` - Comprehensive performance comparison chart

### 6.3 Data Files (Temporarily Generated)

Temporary data files are generated during the exercises, including:

- Sample data files in CSV format
- Sample data files in Parquet format (using different compression algorithms)
- Partitioned data directory structures
- Nested data structure files

These temporary files are automatically cleaned up after the exercises are completed, leaving only the final analysis results.

---
