# Battery-First Design

ZDB is built from the ground up to optimize for battery life. This guide explains the philosophy and techniques.

---

## The Problem

Traditional databases optimize for raw throughput:

- **Immediate writes** = constant disk wake-ups
- **Background threads** = CPU never sleeps
- **Aggressive caching** = memory pressure
- **No thermal awareness** = device overheating

**Result:** Apps drain 5-10% battery per hour just for database operations.

---

## ZDB's Solution

### 1. Write Batching

Instead of writing each operation immediately:

```
Traditional:  put() → fsync → put() → fsync → put() → fsync
ZDB:          put() → buffer → put() → buffer → flush() → fsync
```

**Impact:** 90-99% fewer wake-ups

### 2. Adaptive Power Modes

ZDB reads battery level and thermal state to adjust behavior:

| Power Mode | Battery | Behavior |
|------------|---------|----------|
| `aggressive` | Charging | Maximum performance |
| `balanced` | 50-100% | Normal operation |
| `saver` | 20-50% | Larger batches, less compression |
| `ultra_saver` | 10-20% | Maximum batching |
| `deep_sleep` | <10% | Only explicit commits |

### 3. Thermal Awareness

ZDB monitors device temperature:

| Thermal State | Action |
|---------------|--------|
| `.normal` | Full speed |
| `.warm` | Reduce background work |
| `.hot` | Defer non-essential I/O |
| `.critical` | Emergency mode only |

### 4. Smart Compression

- **On battery**: Compress more aggressively (save I/O)
- **On charger**: Compress less (save CPU)

---

## Design Principles

### 1. Minimize Wake-ups

```
GOAL: Fewest possible transitions from sleep to active

Strategy:
- Batch writes in memory
- Coalesce flushes
- Avoid polling
```

### 2. Prefer Sequential I/O

```
GOAL: Flash storage is 10x faster for sequential ops

Strategy:
- Append-only WAL
- SSTable compaction in background
- Avoid random reads when possible
```

### 3. Adapt to Context

```
GOAL: Work hard when safe, conserve when critical

Strategy:
- Check battery level periodically
- Throttle on low battery
- Aggressive work only when charging
```

---

## Comparison: ZDB vs SQLite

| Metric | ZDB | SQLite |
|--------|-----|--------|
| Wake-ups per 1000 writes | 1-10 | 100+ |
| Idle battery drain | 0% | ~0.5%/hr |
| Thermal throttling | Built-in | None |
| Charging detection | Yes | No |

---

## Best Practices

### For Mobile Apps

```zig
// Configure for battery efficiency
var db = try TurboDatabase.init(allocator, .{
    .path = "data.db",
    .batch_size = 256 * 1024,  // Large buffer
    .sync_mode = .normal,      // Batch fsyncs
});

// Batch your writes
var batch_keys: [100][]const u8 = undefined;
var batch_values: [100][]const u8 = undefined;
// ... fill batch ...
try db.putBatch(&batch_keys, &batch_values);

// Flush when app goes to background
try db.flush();
```

### For IoT Devices

```zig
// Ultra-conservative settings
var db = try TurboDatabase.init(allocator, .{
    .path = "sensors.db",
    .batch_size = 1024 * 1024,  // 1MB buffer
    .sync_mode = .none,         // No fsync (data in RAM)
});

// Flush only on explicit triggers
if (external_power_available) {
    try db.flush();
}
```

---

## Related Guides

- [Power Management](Power-Management.md) - PowerManager API details
- [Compression](Compression.md) - Adaptive compression strategies
- [Performance Tuning](../benchmarks/Performance-Tuning.md) - Optimization guide
