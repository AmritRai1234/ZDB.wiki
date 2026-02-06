# Power Management

ZDB's `PowerManager` automatically adjusts database behavior based on battery state and thermal conditions.

---

## Overview

The PowerManager reads system state and provides recommendations:

```zig
const PowerManager = @import("power.zig").PowerManager;

var pm = PowerManager.init();
pm.update();  // Refresh readings

// Check current mode
switch (pm.power_mode) {
    .aggressive => // Full speed
    .balanced => // Normal
    .saver => // Conserve
    .ultra_saver => // Critical
    .deep_sleep => // Emergency only
}
```

---

## Power Modes

### Mode Descriptions

| Mode | Battery Level | Behavior |
|------|---------------|----------|
| `aggressive` | Charging + High + Cool | Maximum performance |
| `balanced` | Normal operation | Default behavior |
| `saver` | 20-50% | Larger batches, compress more |
| `ultra_saver` | 10-20% | Maximum batching (1MB) |
| `deep_sleep` | <10% | Only explicit commits |

### Mode Selection Logic

```zig
fn calculatePowerMode(self: *PowerManager) PowerMode {
    // Ultra saver: <10% battery (critical)
    if (self.battery_level < 0.10) return .ultra_saver;
    
    // Saver: <20% battery (low)
    if (self.battery_level < 0.20) return .saver;
    
    // Aggressive: charging + high battery + cool
    if (self.is_charging and 
        self.battery_level > 0.80 and
        self.thermal_state == .normal) {
        return .aggressive;
    }
    
    return .balanced;
}
```

---

## Thermal States

ZDB reads `/sys/class/thermal/thermal_zone0/temp` on Linux:

| State | Temperature | Action |
|-------|-------------|--------|
| `.normal` | <40°C | Full speed |
| `.warm` | 40-50°C | Reduce background work |
| `.hot` | 50-60°C | Defer non-essential I/O |
| `.critical` | >60°C | Emergency mode |

---

## PowerManager API

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `is_charging` | `bool` | True if plugged in |
| `battery_level` | `f32` | 0.0 to 1.0 |
| `thermal_state` | `ThermalState` | Current temperature |
| `power_mode` | `PowerMode` | Computed mode |

### Methods

#### `init() PowerManager`

Creates a new PowerManager with default values.

#### `update()`

Refreshes battery and thermal readings from system.

```zig
pm.update();  // Call periodically (e.g., every 60 seconds)
```

#### `shouldDoBackgroundWork() bool`

Returns true if it's safe to do background compaction.

```zig
if (pm.shouldDoBackgroundWork()) {
    try compactSSTables();
}
```

#### `shouldFlush(pending_bytes, time_since_last_flush_ms) bool`

Returns true if buffer should be flushed.

| Mode | Flush Condition |
|------|-----------------|
| `aggressive` | >32KB or >5 seconds |
| `balanced` | >64KB or >30 seconds |
| `saver` | >256KB or >120 seconds |
| `ultra_saver` | >1MB or >10 minutes |
| `deep_sleep` | Never (explicit only) |

#### `shouldCompress(size) bool`

Returns true if value should be compressed.

| Mode | Compress if |
|------|-------------|
| `aggressive` | >256 bytes |
| `balanced` | >128 bytes |
| `saver` | >64 bytes |
| `ultra_saver` | Always |
| `deep_sleep` | Always |

#### `getBatchSize() usize`

Recommended write buffer size.

| Mode | Batch Size |
|------|------------|
| `aggressive` | 32 KB |
| `balanced` | 64 KB |
| `saver` | 256 KB |
| `ultra_saver` | 1 MB |
| `deep_sleep` | 1 MB |

#### `getCompressionLevel() i32`

LZ4 compression level to use.

| Mode | Level |
|------|-------|
| `aggressive` | 1 (fastest) |
| `balanced` | 3 |
| `saver` | 6 |
| `ultra_saver` | 9 (best ratio) |
| `deep_sleep` | 9 |

---

## Statistics

Access power-related stats:

```zig
const stats = pm.getStats();
stats.wake_ups_saved;           // Wake-ups avoided
stats.bytes_saved_by_compression;
stats.operations_deferred;
stats.current_mode;
stats.battery_level;
stats.is_charging;
stats.thermal_state;
```

---

## Platform Support

### Linux

Reads from sysfs:
- Battery: `/sys/class/power_supply/BAT0/`
- Temp: `/sys/class/thermal/thermal_zone0/temp`

### iOS/Android

Uses platform-specific FFI bindings (see [Platform Integration](../platforms/iOS-Integration.md)).

### WASM

Returns defaults (charging, full battery, normal temp).

---

## Example Integration

```zig
const TurboDatabase = @import("turbo_database.zig").TurboDatabase;
const PowerManager = @import("power.zig").PowerManager;

var pm = PowerManager.init();
var db = try TurboDatabase.init(allocator, .{
    .path = "data.db",
    .batch_size = pm.getBatchSize(),
});

// Periodic update
while (running) {
    pm.update();
    
    if (pm.shouldFlush(db.write_buffer.items.len, elapsed_ms)) {
        try db.flush();
    }
    
    std.time.sleep(60 * std.time.ns_per_s);  // 1 minute
}
```
