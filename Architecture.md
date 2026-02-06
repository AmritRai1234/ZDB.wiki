# Architecture

ZDB combines the best parts of proven database architectures to create the ultimate **battery-first** embedded database.

---

## Design Philosophy

Traditional databases optimize for raw throughput. ZDB optimizes for:

| Priority | Focus |
|----------|-------|
| **1st** | Battery efficiency |
| **2nd** | Storage efficiency |
| **3rd** | Developer experience |
| **4th** | Raw performance |

---

## Hybrid Architecture

ZDB uses a three-layer hybrid design:

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Layer 1: HOT PATH (Hash Table + mmap)              │    │
│  │  • 5M lookups/sec                                   │    │
│  │  • Linear probing, cache-friendly                   │    │
│  │  • Zero-copy reads via getBorrowed()                │    │
│  └─────────────────────────────────────────────────────┘    │
│                           ↓                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Layer 2: WARM PATH (LSM-inspired SSTables)         │    │
│  │  • Sorted key-value pairs                           │    │
│  │  • Bloom filters for fast negative lookups          │    │
│  │  • Range query support                              │    │
│  └─────────────────────────────────────────────────────┘    │
│                           ↓                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Layer 3: COLD PATH (Columnar storage)              │    │
│  │  • 70-90% compression                               │    │
│  │  • Analytics-friendly                               │    │
│  │  • Minimal battery impact                           │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
├─────────────────────────────────────────────────────────────┤
│                    STORAGE LAYER                             │
│  [Write-Ahead Log]  [SSTables]  [Columnar Files]            │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Components

### 1. TurboIndex (Lock-Free Hash Table)

- **64 shards** for concurrent access
- **Wyhash** for fast hashing
- **Linear probing** for cache-friendly lookups
- **5M lookups/sec**

### 2. Memory-Mapped I/O

- **Zero-copy reads** directly from WAL
- **Lazy initialization** for growing files
- **`getBorrowed()` API** returns borrowed slices
- **4.9M reads/sec**

### 3. Write-Ahead Log (WAL)

- **Append-only** for sequential writes
- **Compact format** minimizes I/O
- **LZ4 compression** for space efficiency

### 4. SSTable (Sorted String Table)

- Immutable sorted key-value files
- **Sparse index** for fast lookups
- **Bloom filter** eliminates unnecessary reads
- **Block-based** for efficient range scans

### 5. PowerManager

- Reads battery level & thermal state
- **5 power modes**: aggressive → deep_sleep
- Adaptive compression and batching

---

## Data Flow

### Write Path

```
1. Write → Write Buffer (in-memory)
2. Buffer full → Flush to WAL (sequential I/O)
3. Update TurboIndex (hash table)
4. Background: Compact WAL → SSTables (battery-aware)
5. Background: Tier to columnar (battery-aware)
```

### Read Path

```
1. Check TurboIndex (hash table) → 5M/sec
2. mmap read from WAL → 4.9M/sec zero-copy
3. Check SSTables (bloom filter first) → 100K/sec
4. Check columnar storage → fast analytics
```

---

## File Formats

### WAL Record Format

```
┌──────────────────────────────────────────┐
│ RecordHeader (packed)                    │
│ • key_len: u16                           │
│ • value_len: u32                         │
│ • checksum: u32                          │
│ • flags: u8 (0x01 = compressed)          │
├──────────────────────────────────────────┤
│ Key: [key_len]u8                         │
├──────────────────────────────────────────┤
│ Value: [value_len]u8 (optionally LZ4)    │
└──────────────────────────────────────────┘
```

### SSTable Format

```
┌──────────────────────────────────────────┐
│ Header                                   │
│ • magic: "SSTABLE1"                      │
│ • version, key_count, offsets            │
├──────────────────────────────────────────┤
│ Data Blocks (sorted key-value pairs)     │
├──────────────────────────────────────────┤
│ Sparse Index                             │
├──────────────────────────────────────────┤
│ Bloom Filter                             │
└──────────────────────────────────────────┘
```

---

## Concurrency Model

| Operation | Lock Type |
|-----------|-----------|
| **Reads** | Shared (multiple readers) |
| **Writes** | Exclusive (single writer) |
| **Index Lookups** | Lock-free (atomic ops) |

---

## Performance Characteristics

| Operation | Current | Target (v1.0) |
|-----------|---------|---------------|
| Point reads (zero-copy) | 4.9M/sec | 5M/sec |
| Point reads (allocation) | 76K/sec | 100K/sec |
| Writes | 791K/sec | 1M/sec |
| Range scans | N/A | 100K/sec |
| Compression ratio | 40-70% | 70-90% |

---

## Why This Architecture?

| vs Pure Hash Table | vs Pure LSM | vs Pure B-Tree |
|--------------------|-------------|----------------|
| ✅ Keep: Fast lookups | ✅ Keep: Write batching | ✅ Keep: Range queries |
| ➕ Add: Range queries | ➕ Add: Faster lookups | ➕ Add: Faster writes |
| ➕ Add: Compression | ➕ Add: Zero-copy reads | ➕ Skip: Complex balancing |

---

## Roadmap

- [x] **v0.1**: Hash table + mmap (current)
- [ ] **v0.2**: LSM integration (range queries)
- [ ] **v0.3**: Columnar storage (analytics)
- [ ] **v0.4**: Adaptive tiering
- [ ] **v1.0**: Production-ready hybrid
