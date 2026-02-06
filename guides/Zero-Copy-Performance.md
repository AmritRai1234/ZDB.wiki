# Zero-Copy Performance

ZDB provides multiple read APIs optimized for different use cases. Zero-copy reads achieve **4.9 million ops/sec**.

---

## Read API Comparison

| Method | Allocation | Copy | Speed | Use Case |
|--------|------------|------|-------|----------|
| `get()` | ✅ Yes | ✅ Yes | 76K/sec | Simple usage |
| `getBorrowed()` | ❌ No | ❌ No | 4.9M/sec | Read-only access |
| `getInto()` | ❌ No | ✅ Yes | 3.8M/sec | Reusable buffer |

---

## `getBorrowed()` - True Zero-Copy

Returns a slice pointing directly into memory-mapped storage.

```zig
const borrowed = try db.getBorrowed("user:123");
// borrowed points directly to mmap'd WAL
// NO allocation, NO copy!

std.debug.print("Value: {s}\n", .{borrowed});
// ⚠️ Do NOT free borrowed!
```

### When to Use

✅ **Read-only operations**
✅ **Short-lived access** (before next write)
✅ **Hot code paths**

### When NOT to Use

❌ **Modifying the value**
❌ **Long-term storage** (pointer may become invalid)
❌ **Compressed values** (must decompress)

---

## `getInto()` - Zero-Allocation

Copies value into caller-provided buffer.

```zig
var buffer: [4096]u8 = undefined;
const len = try db.getInto("user:123", &buffer);
const value = buffer[0..len];
```

### When to Use

✅ **Reusing buffers** in hot loops
✅ **Stack-allocated buffers** (no heap)
✅ **Thread-local processing**

### With Pre-Computed Hash

For maximum performance with repeated lookups:

```zig
const key = "hot:key";
const hash = std.hash.Wyhash.hash(0, key);

// Later, in hot path:
const len = try db.getIntoWithHash(key, hash, &buffer);
```

---

## `get()` - Standard Read

Allocates and returns a copy.

```zig
const value = try db.get("user:123", allocator);
defer allocator.free(value);  // Must free!
```

### When to Use

✅ **Long-lived values**
✅ **When you need ownership**
✅ **Simple code (convenience)**

---

## Batch Reads

For multiple keys, use batch API:

```zig
var keys = [_][]const u8{ "key1", "key2", "key3" };
var buffers: [3][1024]u8 = undefined;
var buffer_slices: [3][]u8 = undefined;
for (&buffer_slices, 0..) |*buf, i| {
    buf.* = &buffers[i];
}
var results: [3]usize = undefined;

db.getBatchInto(&keys, &buffer_slices, &results);

for (results, 0..) |len, i| {
    if (len > 0) {
        const value = buffer_slices[i][0..len];
        // Process value
    }
}
```

---

## Performance Benchmark

```
ZDB Read Performance (1M operations)
------------------------------------
getBorrowed():     4,900,000 ops/sec (zero-copy)
getInto():         3,800,000 ops/sec (zero-alloc)
get():                76,000 ops/sec (with alloc)

Improvement: 64x faster with zero-copy!
```

---

## How It Works

### Memory-Mapped I/O

```
┌─────────────────────────────────────┐
│  Application Address Space          │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  db.getBorrowed() returns    │  │
│  │  pointer directly here ──────┼──┼──┐
│  └──────────────────────────────┘  │  │
└─────────────────────────────────────┘  │
                                         │
┌─────────────────────────────────────┐  │
│  Kernel mmap Region                 │  │
│  (pages mapped on demand)           │◄─┘
└─────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  WAL File on Disk                   │
│  mydb.db.wal                        │
└─────────────────────────────────────┘
```

### Lazy Mapping

ZDB uses `mmap` with lazy initialization:

1. Initial mapping covers current file size
2. As file grows, mapping is extended
3. OS loads pages on demand (no upfront I/O)

---

## Best Practices

### 1. Profile First

```zig
// Measure before optimizing
const timer = try std.time.Timer.start();
for (0..10000) |_| {
    const v = try db.getBorrowed("key");
    _ = v;
}
const elapsed = timer.read();
```

### 2. Match API to Use Case

```zig
// Short-lived read → getBorrowed
const temp = try db.getBorrowed("config");
doSomething(temp);

// Need ownership → get
const permanent = try db.get("user", allocator);
self.cached_user = permanent;

// Hot loop → getInto
var buf: [256]u8 = undefined;
for (keys) |key| {
    const len = try db.getInto(key, &buf);
    process(buf[0..len]);
}
```

### 3. Avoid Mixing

```zig
// ❌ Bad: getBorrowed then modify
const borrowed = try db.getBorrowed("key");
borrowed[0] = 'X';  // UNDEFINED BEHAVIOR!

// ✅ Good: get then modify
var owned = try db.get("key", allocator);
owned[0] = 'X';
try db.put("key", owned);
```

---

## Related

- [Architecture](../Architecture.md) - Memory-mapped I/O design
- [API Reference](../API-Reference.md) - Complete read API docs
- [Performance Tuning](../benchmarks/Performance-Tuning.md) - Optimization tips
