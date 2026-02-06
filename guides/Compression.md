# Compression

ZDB uses LZ4 compression to reduce storage size and I/O operations.

---

## Overview

ZDB supports two compression algorithms:

| Algorithm | Speed | Ratio | Use Case |
|-----------|-------|-------|----------|
| **LZ4** | 4-10x faster | 40-60% | Default, real-time |
| **zstd** | Slower | 60-80% | Cold data archival |

---

## LZ4 Compression

### Compression Levels

```zig
pub const CompressionLevel = enum(i32) {
    fastest = 1,   // LZ4 fast mode
    fast = 3,      // LZ4 fast mode
    default = 9,   // LZ4 HC (high compression)
    best = 12,     // LZ4 HC max
};
```

| Level | Speed | Ratio | Use When |
|-------|-------|-------|----------|
| `fastest` | ~750 MB/s | 40% | Charging, hot data |
| `fast` | ~600 MB/s | 45% | Normal operation |
| `default` | ~100 MB/s | 55% | On battery |
| `best` | ~50 MB/s | 60% | Cold data |

### Minimum Size

Data smaller than 128 bytes is NOT compressed (overhead exceeds benefit).

```zig
pub const MIN_COMPRESS_SIZE = 128;
```

---

## When Compression is Applied

### Write Path

```zig
// In TurboDatabase.put()
const should_compress = value.len >= compression.MIN_COMPRESS_SIZE and
                        self.config.compression;

if (should_compress) {
    const compressed = try compression.compress(allocator, value, level);
    // Store compressed data
    header.flags |= 0x01;  // Mark as compressed
}
```

### Power-Aware Compression

PowerManager adjusts compression based on battery:

| Power Mode | Compress If | Level |
|------------|-------------|-------|
| `aggressive` | >256 bytes | 1 (fastest) |
| `balanced` | >128 bytes | 3 |
| `saver` | >64 bytes | 6 |
| `ultra_saver` | Always | 9 |

**Rationale:** On battery, compress more to save I/O (battery) at cost of CPU.

---

## API Reference

### `compress(allocator, data, level) ![]u8`

Compresses data using LZ4.

```zig
const lz4 = @import("compression_lz4.zig");

const original = "Hello, World! " ** 100;  // 1400 bytes
const compressed = try lz4.compress(allocator, original, .default);
defer allocator.free(compressed);
// compressed is ~200 bytes (85% reduction)
```

**Returns:** Compressed data, or copy of original if compression doesn't help.

### `decompress(allocator, compressed, original_size) ![]u8`

Decompresses LZ4 data.

```zig
const decompressed = try lz4.decompress(allocator, compressed, 1400);
defer allocator.free(decompressed);
```

### `compressionRatio(original, compressed) f32`

Calculates compression ratio.

```zig
const ratio = lz4.compressionRatio(1400, 200);
// ratio = 0.143 (86% saved)
```

---

## Configuration

### Enable/Disable

```zig
var db = try TurboDatabase.init(allocator, .{
    .path = "data.db",
    .compression = true,  // Default: true
});
```

### When to Disable

- **Already compressed data** (images, video, encrypted)
- **Very small values** (<128 bytes)
- **CPU-constrained devices**
- **Random/high-entropy data**

---

## Storage Savings

### Typical Results

| Data Type | Original | Compressed | Savings |
|-----------|----------|------------|---------|
| JSON | 10 KB | 2 KB | 80% |
| Text logs | 100 KB | 15 KB | 85% |
| Protobuf | 5 KB | 2 KB | 60% |
| Random bytes | 10 KB | 10 KB | 0% |

### Real Benchmark

```
ZDB Compression Benchmark (1M values)
-------------------------------------
Original size:    1.2 GB
Compressed size:  450 MB
Ratio:            62% savings
Compress speed:   ~450 MB/s
Decompress speed: ~2.5 GB/s
```

---

## Best Practices

### 1. Let ZDB Decide

```zig
// Good: Let ZDB apply compression intelligently
try db.put(key, value);  // Auto-compressed if beneficial
```

### 2. Pre-Compress Large Blobs

```zig
// For very large values, consider pre-compressing
const blob = loadHugeBlob();  // 100 MB
const compressed = try lz4.compress(allocator, blob, .best);
try db.put("large:blob", compressed);

// Store metadata about compression
try db.put("large:blob:meta", "{\"compressed\":true,\"original_size\":104857600}");
```

### 3. Disable for Encrypted Data

```zig
// Encrypted data doesn't compress well
var db = try TurboDatabase.init(allocator, .{
    .path = "encrypted.db",
    .compression = false,  // Don't waste CPU
});
```

---

## Related

- [Battery-First Design](Battery-First-Design.md) - Power-aware compression
- [Storage Engine](Storage-Engine.md) - How compressed data is stored
- [Performance Tuning](../benchmarks/Performance-Tuning.md) - Compression trade-offs
