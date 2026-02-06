# YCSB Benchmarks

ZDB is benchmarked against the Yahoo! Cloud Serving Benchmark (YCSB) standard.

---

## What is YCSB?

YCSB is an industry-standard benchmark for key-value databases, developed by Yahoo! Research. It provides:

- **Standardized workloads** (A-F)
- **Zipfian distribution** (realistic access patterns)
- **Reproducible results**

---

## Running Benchmarks

### ZDB YCSB

```bash
cd /path/to/ZDB
zig build ycsb
./zig-out/bin/ycsb_bench
```

### RocksDB Comparison

```bash
./bench/rocksdb_bench
```

---

## Benchmark Results

### ZDB vs RocksDB 9.10

Tested on the same machine with identical parameters:

| Workload | ZDB | RocksDB | Winner |
|----------|-----|---------|--------|
| **Load (writes)** | 791K ops/sec | 495K ops/sec | **ZDB 1.6x** |
| **A (50/50 R/W)** | 318K ops/sec | 251K ops/sec | **ZDB 1.27x** |
| **B (95/5 R/W)** | 310K ops/sec | 204K ops/sec | **ZDB 1.52x** |
| **C (100% Read)** | 359K ops/sec | 235K ops/sec | **ZDB 1.52x** |
| **F (Read-Modify-Write)** | 247K ops/sec | 162K ops/sec | **ZDB 1.52x** |

**Overall: ZDB is 1.5x faster than RocksDB!**

---

## Workload Descriptions

### Workload A - Update Heavy
- **50% Read, 50% Update**
- Use case: Session store

### Workload B - Read Mostly
- **95% Read, 5% Update**
- Use case: Photo tagging

### Workload C - Read Only
- **100% Read**
- Use case: User profile cache

### Workload D - Read Latest
- **95% Read, 5% Insert**
- Reads skew to recent inserts
- Use case: User status updates

### Workload E - Short Ranges
- **95% Scan, 5% Insert**
- Short range queries
- Use case: Threaded conversations

### Workload F - Read-Modify-Write
- **50% Read, 50% Read-Modify-Write**
- Use case: User database

---

## Zipfian Distribution

YCSB uses Zipfian distribution to simulate realistic access patterns:

- **Popular keys** are accessed frequently
- **Most keys** are rarely accessed
- Matches real-world workloads (80/20 rule)

```
Access Frequency
     │
 100%├──●
     │   ●
     │    ●
     │     ●●
     │       ●●●●
     │           ●●●●●●●●●●
   0%└────────────────────────► Keys (rank order)
```

---

## Test Configuration

Default benchmark parameters:

| Parameter | Value |
|-----------|-------|
| Record count | 1,000,000 |
| Operation count | 1,000,000 |
| Key size | 16 bytes |
| Value size | 100 bytes |
| Threads | 1 |

---

## Interpreting Results

### ops/sec (Operations per Second)

Higher is better. Measures throughput.

### Latency Percentiles

| Percentile | Meaning |
|------------|---------|
| p50 | Median latency |
| p95 | 95th percentile (tail) |
| p99 | 99th percentile |
| p99.9 | Worst case |

### Example Output

```
ZDB YCSB Benchmark
==================
Workload: A (50/50 read/update)
Records: 1,000,000
Operations: 1,000,000

Load Phase:
  - Throughput: 791,234 ops/sec
  - Latency p50: 1.2µs
  - Latency p99: 15µs

Run Phase:
  - Throughput: 318,456 ops/sec
  - Read latency p50: 0.8µs
  - Update latency p50: 1.5µs
```

---

## Custom Benchmarks

### Running Specific Workloads

```bash
# Workload A only
./zig-out/bin/ycsb_bench --workload=a

# Custom record count
./zig-out/bin/ycsb_bench --records=10000000

# Multiple threads
./zig-out/bin/ycsb_bench --threads=4
```

### TurboDatabase Benchmark

For raw performance without YCSB overhead:

```bash
zig build bench-turbo
./zig-out/bin/bench_turbo
```

---

## Related

- [Comparisons](Comparisons.md) - ZDB vs SQLite, RocksDB
- [Performance Tuning](Performance-Tuning.md) - Optimization tips
- [Architecture](../Architecture.md) - Why ZDB is fast
