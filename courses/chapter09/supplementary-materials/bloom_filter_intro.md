# Bloom Filter: Trading Allowable Errors for Exceptional Space Efficiency

## Reading Guide

In the preceding article on **Membership Test**, we identified an important conclusion: when the universe of a dataset is extremely large and sparse (for example, HBase RowKeys), an "absolutely accurate" data structure such as a bitmap becomes impractical because of excessive memory consumption.

In such cases, engineering systems typically choose a compromise: the **Bloom Filter**.

This article explores the design philosophy of Bloom filters: **rather than pursuing 100% accuracy, they achieve orders-of-magnitude improvements in space efficiency by allowing an extremely small probability of false positives.**

Recommended reading order:

1. **Principles**: Understand how multiple hash functions are used to "compress" information.
2. **Implementation**: Implement a simple Bloom filter yourself using Python.
3. **Engineering applications**: Understand its practical value in systems such as HBase and Redis.

## Learning Objectives

After reading this article, you should be able to:

- Illustrate or verbally explain the Bloom filter's add and contains operations.
- Understand why **False Positives** (incorrectly reporting membership) occur and why **False Negatives** (incorrectly reporting non-membership) never occur.
- Understand the trade-offs among the Bloom filter's core parameters: bit array size, number of hash functions, and false-positive rate.

---

## I. From Bitmap to Bloom Filter: A Conceptual Leap

### 1. Review of Bitmap Limitations

The core idea of a bitmap is a **one-to-one mapping**: every possible integer has its own dedicated bit position.

- **Advantages**: Absolute accuracy and fast queries.
- **Disadvantages**: Space consumption depends on the **maximum possible value** (the universe), rather than the **actual number of elements**.

**Hypothetical scenario**:
Suppose we want to store one billion URLs (strings). Each URL can be regarded as an extremely large integer. If we use a bitmap, we need a bit array capable of covering every possible URL, which is physically infeasible.

### 2. Solution: Sharing and Hashing

If we cannot allocate a dedicated position to every URL, can they **share** a smaller bit array?

We can use **hash functions** to map arbitrary URLs into a bit array of fixed size (say $m$ bits).
However, an obvious problem arises: **hash collisions**.
If URL A and URL B map to the same position, they become indistinguishable during a query.

The ingenuity of the Bloom filter is this: **if one hash function is prone to collisions, use several.**

---

## II. Core Mechanism: Multiple Hash Functions Working Together

A Bloom filter consists of two components:

1. A **bit array** of length $m$ (initially all zeros).
2. $k$ independent **hash functions**.

### 1. Adding an Element (Add)

When adding element $x$ to the set:

1. Calculate the hash of $x$ separately using each of the $k$ hash functions.
2. Take each of the $k$ hash values modulo $m$ to obtain $k$ array indices.
3. Set the bits at **all $k$ positions to 1**.

### 2. Querying an Element (Contains)

When checking whether element $y$ exists:

1. Use the same $k$ hash functions to calculate the hashes of $y$, obtaining $k$ indices.
2. Check the values at these $k$ positions in the bit array:
   - **If any position is 0** $\rightarrow$ **definitely absent** (if the element had been inserted, the bit would already have been set to 1).
   - **If all positions are 1** $\rightarrow$ **possibly present** (other elements may coincidentally have set all these positions to 1).

### 3. Illustrative Example

Suppose $m=10$ and $k=3$.

**Step 1: Insert "HBase"**:

- Hash1("HBase") % 10 = 1
- Hash2("HBase") % 10 = 4
- Hash3("HBase") % 10 = 7
- **Action**: Set indices [1, 4, 7] to 1.

**Step 2: Insert "Java"**:

- Hash1("Java") % 10 = 2
- Hash2("Java") % 10 = 4 _(Note: index 4 is reused)_
- Hash3("Java") % 10 = 8
- **Action**: Set indices [2, 4, 8] to 1.

**Step 3: Query "Python" (not previously inserted)**:

- Hash1("Python") % 10 = 1 _(matches a bit set by "HBase")_
- Hash2("Python") % 10 = 8 _(matches a bit set by "Java")_
- Hash3("Python") % 10 = 5 _(it is 0!)_
- **Conclusion**: **Definitely absent**.

**Step 4: Query "HBase" (previously inserted)**:

- Hash1("HBase") % 10 = 1 _(matches a bit set by "HBase")_
- Hash2("HBase") % 10 = 4 _(matches a bit set by "HBase")_
- Hash3("HBase") % 10 = 7 _(matches a bit set by "HBase")_
- **Conclusion**: **Possibly present** (other elements might also coincidentally have set all these positions to 1).

---

## III. Code Implementation (Python Example)

To make the concept more intuitive, we implement a basic version in Python.

```python
import mmh3  # Requires the mmh3 library: pip install mmh3
from bitarray import bitarray  # Requires the bitarray library: pip install bitarray

class SimpleBloomFilter:
    def __init__(self, size, hash_count):
        """
        Initialize the Bloom filter
        :param size: Size of the bit array (m)
        :param hash_count: Number of hash functions (k)
        """
        self.size = size
        self.hash_count = hash_count
        self.bit_array = bitarray(size)
        self.bit_array.setall(0)  # Initialize all bits to 0

    def add(self, item):
        """Add an element"""
        for i in range(self.hash_count):
            # Use different mmh3 hash seeds to simulate multiple hash functions
            index = mmh3.hash(item, i) % self.size
            self.bit_array[index] = 1

    def contains(self, item):
        """
        Check whether an element exists
        :return: False (definitely absent) or True (possibly present)
        """
        for i in range(self.hash_count):
            index = mmh3.hash(item, i) % self.size
            if self.bit_array[index] == 0:
                return False  # If any bit is 0, the element cannot be present
        return True  # All bits are 1; possibly present (risk of false positives)

# --- Test code ---
if __name__ == "__main__":
    # Create a small filter for observation (same parameters as the example: m=10, k=3)
    bf = SimpleBloomFilter(size=10, hash_count=3)

    # 1. Add data
    bf.add("HBase")
    bf.add("Java")

    # Print the current bit array to observe the positions set to 1
    # Note: Actual indices depend on mmh3 hash values and may differ from
    # the assumed (1, 4, 7) in the article, but the principle is the same
    print(f"Current Bit Array: {bf.bit_array.to01()}")

    # 2. Query
    print(f"HBase exists?  {bf.contains('HBase')}")   # Should be True
    print(f"Python exists? {bf.contains('Python')}")  # Should be False (unless a false positive occurs)
```

> **Notes on the code**:
>
> 1. MMH3 (MurmurHash3), provided by the mmh3 library, is a widely used industrial hashing algorithm with high speed and uniform distribution.
> 2. Varying the seed (parameter i) to simulate $k$ different hash functions is a standard implementation technique.

---

## IV. Deeper Understanding: False Positives

### 1. Why Do False Positives Occur?

Returning to the illustrative example above, suppose we query a new word, "Rust":

- Hash1("Rust") = 1
- Hash2("Rust") = 4
- Hash3("Rust") = 8

Although we have never inserted "Rust", positions [1, 4, 8] have already been set to 1 collectively by "HBase" (1, 4) and "Java" (4, 8).
The Bloom filter therefore reports, "Rust may be present." This is a **false positive**.

### 2. Why Do False Negatives Not Occur?

If an element has actually been inserted, its corresponding $k$ bits **must** have been set to 1. These bits never revert to 0 (Bloom filters do not support deletion unless a Counting Bloom Filter variant is used).
Therefore, finding even one zero is sufficient to establish that the element has **definitely** never been inserted.

### 3. Key Insight: It Is More Like a Rapid Exclusion Filter

Precisely because "absent" is 100% accurate while "present" is subject to uncertainty, **the greatest engineering value of a Bloom filter often lies in determining non-membership rather than membership.**

- **Scenario characteristics**: When most queries are expected to return nothing (for example, checking whether an infrequently accessed key exists in an HFile or preventing cache penetration).
- **Strategy**: Use the Bloom filter to quickly say "no."
  - If it says **"no"**: We can return immediately with 100% confidence, **saving** subsequent expensive disk I/O or database queries.
  - If it says **"yes"**: Only then do we perform subsequent operations (although there is a small chance of an unnecessary lookup, the cost is greatly reduced compared with querying everything).

In other words, its core role in distributed systems is **screening**, not **confirmation**.

---

## V. The Art of Engineering Design: Parameter Trade-Offs

In practical engineering, we cannot arbitrarily choose $m$ (array size) and $k$ (number of hashes). There are strict mathematical relationships between them.

Suppose we want to store $n$ elements, with an expected false-positive rate not exceeding $p$.

### 1. Core Formulas

According to Bloom's (1970) derivation:

1. **Optimal number of hash functions $k$**:
   $$ k = \frac{m}{n} \ln 2 \approx 0.7 \times \frac{m}{n} $$

2. **Required bit array size $m$**:
   $$ m = - \frac{n \ln p}{(\ln 2)^2} \approx - \frac{n \ln p}{0.48} $$

### 2. Intuitive Conclusions

- **Want to reduce the false-positive rate $p$**? You need a larger $m$ (more space).
- **Is a larger $k$ always better**? No. If $k$ is too small, collisions are frequent; if $k$ is too large, each element fills the array too rapidly and queries become slower. The optimal $k$ is generally determined by $m/n$.

**Engineering rule of thumb**:
If the desired false-positive rate is $p \approx 1\%$, then $m \approx 9.6 \times n$ is required.
In other words, **only approximately 10 bits per element on average** are needed to keep the false-positive rate within 1%.
For comparison, instead of storing a 32-byte (256-bit) string, a Bloom filter needs only 10 bits, yielding a 25-fold reduction in space!

---

## VI. Typical Application Scenarios

### 1. HBase / Cassandra (Reducing Disk I/O)

This is precisely the scenario discussed in the preceding article.

- **Problem**: Performance is poor if every Get request scans HFiles on disk.
- **Solution**: Attach a Bloom filter to each HFile.
- **Effect**: If the Bloom filter says "absent", there is definitely no need to read the disk file. This filters out a large number of unnecessary requests.

### 2. Web Crawlers (URL Deduplication)

- **Problem**: A crawler must record which URLs it has already crawled to avoid infinite loops. The number of URLs can reach several billion.
- **Solution**: Use a Bloom filter to record visited URLs.
- **Trade-off**: If a false positive occurs (an uncrawled URL is incorrectly classified as already crawled), the consequence is merely that one web page is missed, which is generally acceptable.

### 3. Redis Cache Penetration Protection

- **Problem**: Attackers issue large numbers of requests for keys that do not exist in the database, bypassing the cache and overwhelming the database directly.
- **Solution**: Place a Bloom filter before the cache layer to record all valid keys.
- **Effect**: Invalid keys are intercepted by the Bloom filter (if it says "absent", the key is definitely absent), protecting the backend database.

---

## VII. Summary

The Bloom filter exemplifies the wisdom of **trade-offs** in system design:

| **Desired outcome...** | **Required sacrifice...** |
| :------------------ | :--------------------- |
| **Exceptional space efficiency** | Accept a certain **false-positive rate** |
| **O(1) query speed** | Give up the ability to **delete elements** |
| **Handle massive datasets** | Give up **100% accuracy** |

In distributed systems, this design pattern of **sacrificing accuracy on noncritical paths in exchange for performance** is widespread. The Bloom filter offers an opportunity to master this important engineering mindset.

---

### References

- Burton H. Bloom. "Space/Time Trade-offs in Hash Coding with Allowable Errors." _Communications of the ACM_, 1970.
- [Google Guava BloomFilter Implementation](https://github.com/google/guava/wiki/HashingExplained)
- [Redis Bloom Filter Module](https://redis.io/docs/data-types/probabilistic/bloom-filter/)
