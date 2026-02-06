# Performance Tuning

Optimize ZDB for your specific use case.

---

## Configuration Options

### Batch Size

Controls write buffer size before flushing.

| Value | Trade-off |
|-------|-----------|
| Small (16KB) | Lower latency, more I/O |
| Default (64KB) | Balanced |
| Large (256KB+) | Higher throughput, more memory |

```zig
var db = try TurboDatabase.init(allocator, .{
    .path = "data.db",
    .batch_size = 256 * 1024,  // 256KB for high throughput
});
```

**Recommendation:**
- **Mobile/IoT**: 256KB-1MB (maximize battery)
- **Desktop**: 64KB-128KB
- **Server**: 32KB-64KB (lower latency)

### Sync Mode

| Mode | Durability | Speed |
|------|------------|-------|
| `.none` | None | Fastest |
| `.normal` | Crash-safe | Balanced |
| `.full` | Transaction-safe | Slowest |

**Recommendation:**
- **Cache data**: `.none`
- **General use**: `.normal`
- **Financial data**: `.full`

### Compression

```zig
.compression = true,  // Enable LZ4
```

**When to disable:**
- Pre-compressed data (images, video)
- Encrypted data
- Very small CPU devices

---

## Read Optimization

### Use Zero-Copy APIs

| Method | Speed | Allocations |
|--------|-------|-------------|
| `get()` | 76K/sec | Yes |
| `getInto()` | 3.8M/sec | No |
| `getBorrowed()` | 4.9M/sec | No |

```zig
// ❌ Slow
const value = try db.get(key, allocator);
defer allocator.free(value);

// ✅ Fast
var buf: [1024]u8 = undefined;
const len = try db.getInto(key, &buf);
```

### Pre-compute Hashes

For hot keys, compute hash once:

```zig
const hot_key = "frequently:accessed";
const hash = std.hash.Wyhash.hash(0, hot_key);

// Later, in hot path:
const len = try db.getIntoWithHash(hot_key, hash, &buf);
```

### Batch Reads

```zig
db.getBatchInto(&keys, &buffers, &results);
```

---

## Write Optimization

### Batch Writes

```zig
// ❌ Slow: 71K ops/sec
for (items) |item| {
    try db.put(item.key, item.value);
}

// ✅ Fast: 791K ops/sec
try db.putBatch(&keys, &values);
```

### Reduce Flushes

```zig
// Large batch size = fewer flushes
.batch_size = 1024 * 1024,  // 1MB
```

### Disable Sync for Bulk Loads

```zig
// For initial data load
var db = try TurboDatabase.init(allocator, .{
    .path = "data.db",
    .sync_mode = .none,  // No fsync
});

// Load data...
for (records) |r| {
    try db.put(r.key, r.value);
}
try db.flush();

// Re-open with normal sync
db.deinit();
db = try TurboDatabase.init(allocator, .{
    .path = "data.db",
    .sync_mode = .normal,
});
```

---

## Memory Optimization

### Buffer Reuse

```zig
// Reuse buffers in loops
var buf: [4096]u8 = undefined;
for (keys) |key| {
    const len = try db.getInto(key, &buf);
    process(buf[0..len]);
}
```

### Arena Allocation

For batch operations:

```zig
var arena = std.heap.ArenaAllocator.init(std.heap.page_allocator);
defer arena.deinit();

for (keys) |key| {
    const value = try db.get(key, arena.allocator());
    // No need to free individually
}
// All freed at once when arena.deinit() is called
```

---

## Power Optimization

### Adaptive Settings

```zig
const PowerManager = @import("power.zig").PowerManager;

var pm = PowerManager.init();
pm.update();

var db = try TurboDatabase.init(allocator, .{
    .path = "data.db",
    .batch_size = pm.getBatchSize(),
    .compression = pm.power_mode != .aggressive,
});
```

### Background Flush

Only flush when idle:

```zig
if (app_is_idle and pm.shouldDoBackgroundWork()) {
    try db.flush();
}
```

---

## Profiling

### Built-in Stats

```zig
const reads = db.stats.reads.load(.monotonic);
const writes = db.stats.writes.load(.monotonic);
const cache_hits = db.stats.cache_hits.load(.monotonic);

const hit_rate = @as(f64, cache_hits) / @as(f64, reads);
```

### Benchmark Tool

```bash
zig build bench-turbo
./zig-out/bin/bench_turbo
```

---

## Checklist

| Goal | Action |
|------|--------|
| **Faster reads** | Use `getBorrowed()` or `getInto()` |
| **Faster writes** | Use `putBatch()`, increase batch size |
| **Less memory** | Buffer reuse, arena allocation |
| **Better battery** | Increase batch size, use power manager |
| **More durability** | Set `.sync_mode = .full` |

---

## Related

- [YCSB Benchmarks](YCSB-Benchmarks.md) - Benchmark results
- [Zero-Copy Performance](../guides/Zero-Copy-Performance.md) - Read optimization
- [Power Management](../guides/Power-Management.md) - Battery optimization
