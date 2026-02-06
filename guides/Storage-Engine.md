# Storage Engine

ZDB's storage engine combines a Write-Ahead Log (WAL) with SSTables for durability and performance.

---

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     WRITE PATH                               │
│  put() → WriteBuffer → WAL (append) → TurboIndex            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     READ PATH                                │
│  get() → TurboIndex → mmap(WAL) → Value                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    BACKGROUND                                │
│  Compaction: WAL → SSTables (sorted, compressed)            │
└─────────────────────────────────────────────────────────────┘
```

---

## Write-Ahead Log (WAL)

### Purpose

- **Durability**: Data survives crashes
- **Sequential I/O**: Fast writes to flash
- **Zero-copy reads**: mmap for direct access

### Record Format

```
┌──────────────────────────────────────────┐
│ RecordHeader (packed struct, 9 bytes)    │
│ ├─ key_len: u16                          │
│ ├─ value_len: u32                        │
│ ├─ checksum: u32                         │
│ └─ flags: u8                             │
│     • 0x01 = compressed                  │
├──────────────────────────────────────────┤
│ Key: [key_len]u8                         │
├──────────────────────────────────────────┤
│ Value: [value_len]u8                     │
│ (optionally LZ4 compressed)              │
└──────────────────────────────────────────┘
```

### Write Flow

```zig
1. Validate key (1-255 bytes)
2. Optional: Compress value with LZ4
3. Calculate checksum
4. Append to write buffer
5. When buffer full: flush to WAL file
6. Update TurboIndex with offset
```

### File Layout

```
mydb.db.wal
├─ Record 1: [Header][Key][Value]
├─ Record 2: [Header][Key][Value]
├─ Record 3: [Header][Key][Value]
├─ ...
└─ Record N: [Header][Key][Value]
```

---

## TurboIndex

### Lock-Free Hash Table

- **64 shards** for concurrent access
- **Wyhash** algorithm (64-bit)
- **Linear probing** (cache-friendly)

### Index Entry

```zig
const IndexEntry = struct {
    key_hash: u64,        // Wyhash of key
    wal_offset: u64,      // Offset in WAL file
    value_len: u32,       // Size of value
    compressed: bool,     // Was it compressed?
};
```

### Lookup Flow

```
1. Hash key with Wyhash
2. Compute shard: hash & 63
3. Linear probe in shard
4. Compare key hashes
5. Return WAL offset
```

---

## SSTables (Sorted String Tables)

### Purpose

- **Range queries**: Keys are sorted
- **Space efficiency**: Better compression
- **Read amplification**: Bloom filters

### File Format

```
┌──────────────────────────────────────────┐
│ Header (64 bytes)                        │
│ ├─ magic: "SSTABLE1"                     │
│ ├─ version: u32                          │
│ ├─ key_count: u64                        │
│ ├─ data_blocks_count: u32                │
│ ├─ index_offset: u64                     │
│ ├─ bloom_offset: u64                     │
│ └─ compression_type: u8                  │
├──────────────────────────────────────────┤
│ Data Blocks                              │
│ ├─ Block 0: [K1][V1][K2][V2]...         │
│ ├─ Block 1: [K10][V10][K11][V11]...     │
│ └─ Block N: ...                          │
├──────────────────────────────────────────┤
│ Sparse Index                             │
│ (First key of each block + offset)       │
├──────────────────────────────────────────┤
│ Bloom Filter                             │
│ (Probabilistic key existence check)      │
└──────────────────────────────────────────┘
```

### SSTable API

```zig
const SSTable = @import("sstable.zig").SSTable;

// Open existing SSTable
var sst = try SSTable.init(allocator, "data_0001.sst");
defer sst.deinit();

// Point lookup (uses bloom filter)
const value = sst.get("user:123");

// Range scan
var iter = sst.scan("user:100", "user:200");
while (iter.next()) |entry| {
    process(entry.key, entry.value);
}
```

---

## Bloom Filters

### Purpose

Quickly determine if a key is **NOT** in an SSTable.

### Properties

- **False positives**: ~1% (configurable)
- **False negatives**: Never (guaranteed)
- **Size**: ~10 bits per key

### Usage

```zig
// In SSTable.get():
if (self.bloom_filter) |*bf| {
    if (!bf.mayContain(key)) {
        return null;  // Definitely not here!
    }
}
// Key might be here, do full lookup...
```

---

## Compaction

### WAL → SSTable

```
Trigger: WAL size > threshold
1. Sort all entries by key
2. Write to new SSTable file
3. Update index to point to SSTable
4. Truncate WAL
```

### SSTable Tiering

```
Level 0: Recent SSTables (small)
         ↓ Merge when count > 4
Level 1: Merged SSTables (medium)
         ↓ Merge when size > 256MB
Level 2: Large SSTables (cold data)
```

---

## Data Integrity

### Checksums

Every record has a CRC32 checksum:

```zig
const checksum = std.hash.Crc32.hash(key ++ value);
header.checksum = checksum;
```

### Recovery

On startup:
1. Open WAL
2. Scan all records
3. Verify checksums
4. Rebuild index
5. Skip corrupted tail records

---

## File Organization

```
mydb/
├─ mydb.db           # Metadata
├─ mydb.db.wal       # Write-ahead log
├─ data_0001.sst     # SSTable level 0
├─ data_0002.sst     # SSTable level 0
├─ data_0010.sst     # SSTable level 1
└─ LOCK              # File lock
```

---

## Related

- [Architecture](../Architecture.md) - High-level design
- [Compression](Compression.md) - LZ4 compression details
- [Zero-Copy Performance](Zero-Copy-Performance.md) - mmap reads
