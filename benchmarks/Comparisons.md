# Comparisons

How ZDB compares to other databases.

---

## ZDB vs RocksDB

### Performance

| Metric | ZDB | RocksDB | Winner |
|--------|-----|---------|--------|
| Write throughput | 791K ops/sec | 495K ops/sec | **ZDB 1.6x** |
| Read throughput | 359K ops/sec | 235K ops/sec | **ZDB 1.5x** |
| Mixed workload | 318K ops/sec | 251K ops/sec | **ZDB 1.3x** |

### Features

| Feature | ZDB | RocksDB |
|---------|-----|---------|
| Battery optimization | ✅ Yes | ❌ No |
| Thermal awareness | ✅ Yes | ❌ No |
| Zero-copy reads | ✅ Yes | ❌ No |
| Range queries | ⏳ v0.2 | ✅ Yes |
| Transactions | ✅ Basic | ✅ Full ACID |
| Column families | ❌ No | ✅ Yes |

### Resource Usage

| Metric | ZDB | RocksDB |
|--------|-----|---------|
| Binary size | ~100 KB | 10-20 MB |
| Dependencies | 2 (lz4, xxhash) | Many |
| Memory footprint | Low | Higher |

### Best For

- **ZDB**: Mobile apps, battery-powered devices, embedded
- **RocksDB**: Servers, high-throughput systems, complex queries

---

## ZDB vs SQLite

### Performance

| Metric | ZDB | SQLite |
|--------|-----|--------|
| KV writes | 791K ops/sec | 625K ops/sec |
| KV reads | 4.9M ops/sec | ~100K ops/sec |
| Wake-ups (1000 ops) | 1-10 | 100+ |

### Features

| Feature | ZDB | SQLite |
|---------|-----|--------|
| Data model | Key-value | Relational |
| SQL support | ❌ No | ✅ Full SQL |
| Battery optimization | ✅ Yes | ❌ No |
| Thermal awareness | ✅ Yes | ❌ No |
| Zero-copy reads | ✅ Yes | ❌ No |
| ACID transactions | ✅ Basic | ✅ Full |
| Query planning | ❌ No | ✅ Yes |

### Resource Usage

| Metric | ZDB | SQLite |
|--------|-----|--------|
| Binary size | ~100 KB | 1-2 MB |
| Code complexity | 2.5K LOC | 150K LOC |
| Memory footprint | Low | Medium |

### Idle Battery Drain

| Database | Drain |
|----------|-------|
| ZDB | 0% |
| SQLite | ~0.5%/hr |

### Best For

- **ZDB**: Key-value workloads, battery-sensitive apps
- **SQLite**: Complex queries, relational data, existing SQL codebases

---

## ZDB vs IndexedDB (Browser)

### Performance

| Metric | TurboZMDB (WASM) | IndexedDB |
|--------|------------------|-----------|
| Writes | 80K ops/sec | 3K ops/sec |
| Reads | 200K ops/sec | 10K ops/sec |

**TurboZMDB is 27x faster!**

### Features

| Feature | TurboZMDB | IndexedDB |
|---------|-----------|-----------|
| Persistence | In-memory only | Disk (async) |
| API | Promise-based | Complex async |
| Transactions | ❌ | ✅ Yes |
| Indexes | ❌ | ✅ Yes |

### Best For

- **TurboZMDB**: High-performance in-memory caching
- **IndexedDB**: Persistent browser storage

---

## Feature Matrix

| Feature | ZDB | RocksDB | SQLite | LevelDB |
|---------|-----|---------|--------|---------|
| Zero-copy reads | ✅ | ❌ | ❌ | ❌ |
| Battery optimization | ✅ | ❌ | ❌ | ❌ |
| Thermal awareness | ✅ | ❌ | ❌ | ❌ |
| Compression | ✅ LZ4 | ✅ Multiple | ❌ | ✅ Snappy |
| Range queries | ⏳ v0.2 | ✅ | ✅ | ✅ |
| WASM support | ✅ | ❌ | ✅ | ❌ |
| Mobile bindings | ✅ | ✅ | ✅ | ⚠️ Limited |

---

## When to Choose ZDB

✅ **Mobile applications** (iOS, Android)
✅ **Battery-powered devices**
✅ **IoT and embedded systems**
✅ **WebAssembly applications**
✅ **High-performance caching**
✅ **Simple key-value workloads**

❌ **Complex SQL queries** → Use SQLite
❌ **Column families** → Use RocksDB
❌ **Graph data** → Use a graph database
❌ **Full-text search** → Use Elasticsearch

---

## Related

- [YCSB Benchmarks](YCSB-Benchmarks.md) - Detailed benchmark results
- [Architecture](../Architecture.md) - Why ZDB is fast
- [Battery-First Design](../guides/Battery-First-Design.md) - Power optimization
