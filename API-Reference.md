# API Reference

Complete API documentation for ZDB's `TurboDatabase`.

---

## TurboDatabase

The main database struct providing all operations.

### Initialization

#### `init(allocator, config) !*TurboDatabase`

Creates a new database instance.

**Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `allocator` | `std.mem.Allocator` | Memory allocator |
| `config` | `TurboConfig` | Database configuration |

**Returns:** `*TurboDatabase` or error

**Example:**
```zig
var db = try TurboDatabase.init(allocator, .{
    .path = "data.db",
    .batch_size = 64 * 1024,
    .sync_mode = .normal,
});
defer db.deinit();
```

#### `deinit(self)`

Closes the database, flushes pending writes, and releases resources.

```zig
db.deinit();
```

---

## Write Operations

### `put(key, value) !void`

Stores a key-value pair.

**Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `[]const u8` | Key (1-255 bytes) |
| `value` | `[]const u8` | Value (any size) |

**Errors:**
- `error.InvalidKey` - Key empty or > 255 bytes

**Example:**
```zig
try db.put("user:123", "Alice");
try db.put("config:theme", "dark");
```

### `putBatch(keys, values) !void`

Stores multiple key-value pairs efficiently.

**Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `keys` | `[]const []const u8` | Array of keys |
| `values` | `[]const []const u8` | Array of values |

**Example:**
```zig
const keys = [_][]const u8{ "k1", "k2", "k3" };
const values = [_][]const u8{ "v1", "v2", "v3" };
try db.putBatch(&keys, &values);
```

### `flush() !void`

Forces pending writes to disk.

```zig
try db.flush();
```

---

## Read Operations

### `get(key, allocator) ![]u8`

Retrieves a value by key. **Caller must free the result.**

**Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `[]const u8` | Key to lookup |
| `allocator` | `Allocator` | Allocator for result |

**Returns:** Allocated copy of value

**Errors:**
- `error.NotFound` - Key doesn't exist

**Example:**
```zig
const value = try db.get("user:123", allocator);
defer allocator.free(value);
std.debug.print("Value: {s}\n", .{value});
```

### `getBorrowed(key) ![]const u8`

**Zero-copy read.** Returns a borrowed slice from memory-mapped storage.

> ⚠️ **Warning:** Do NOT free the returned slice!

**Returns:** Borrowed slice (valid while database is open)

**Example:**
```zig
const borrowed = try db.getBorrowed("user:123");
// Use borrowed directly - no allocation, no free!
std.debug.print("Value: {s}\n", .{borrowed});
```

### `getInto(key, buffer) !usize`

**Zero-allocation read.** Copies value into caller-provided buffer.

**Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `[]const u8` | Key to lookup |
| `buffer` | `[]u8` | Destination buffer |

**Returns:** Number of bytes written

**Example:**
```zig
var buf: [1024]u8 = undefined;
const len = try db.getInto("user:123", &buf);
const value = buf[0..len];
```

### `getIntoWithHash(key, hash, buffer) !usize`

Zero-allocation read with pre-computed hash for maximum performance.

**Example:**
```zig
const hash = std.hash.Wyhash.hash(0, "user:123");
const len = try db.getIntoWithHash("user:123", hash, &buf);
```

### `getBatchInto(keys, buffers, results)`

Batch read into pre-allocated buffers.

**Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `keys` | `[]const []const u8` | Keys to lookup |
| `buffers` | `[][]u8` | Destination buffers |
| `results` | `[]usize` | Output: bytes per key (0 = not found) |

---

## Configuration

### TurboConfig

```zig
const TurboConfig = struct {
    path: []const u8,           // Database file path
    batch_size: usize = 65536,  // Write buffer size (64KB)
    sync_mode: SyncMode = .normal,
    compression: bool = true,
};
```

### SyncMode

| Mode | Description | Use Case |
|------|-------------|----------|
| `.none` | No fsync | Maximum speed, risk of data loss |
| `.normal` | Fsync on flush | Balanced (default) |
| `.full` | Fsync every write | Maximum durability |

---

## Statistics

### Stats Struct

Access via `db.stats`:

```zig
const Stats = struct {
    reads: std.atomic.Value(u64),
    writes: std.atomic.Value(u64),
    batch_commits: std.atomic.Value(u64),
    bytes_written: std.atomic.Value(u64),
    cache_hits: std.atomic.Value(u64),
};
```

**Example:**
```zig
const writes = db.stats.writes.load(.monotonic);
std.debug.print("Total writes: {}\n", .{writes});
```

---

## Error Handling

### Common Errors

| Error | Cause |
|-------|-------|
| `error.NotFound` | Key doesn't exist |
| `error.InvalidKey` | Key empty or > 255 bytes |
| `error.BufferTooSmall` | getInto buffer too small |
| `error.CompressionFailed` | LZ4 compression error |

---

## Thread Safety

| Operation | Thread-Safe |
|-----------|-------------|
| Read (`get`, `getBorrowed`, `getInto`) | ✅ Yes (shared lock) |
| Write (`put`, `putBatch`) | ✅ Yes (exclusive lock) |
| Index lookup | ✅ Yes (lock-free atomics) |

---

## Performance Tips

1. **Use `getInto()` or `getBorrowed()`** for reads - avoid allocations
2. **Batch writes** with `putBatch()` - amortizes overhead
3. **Pre-compute hashes** with `getIntoWithHash()` for hot keys
4. **Tune `batch_size`** - larger = fewer flushes
5. **Consider `.none` sync** for caches/temporary data
