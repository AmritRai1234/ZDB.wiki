# Getting Started

This guide will help you get ZDB up and running in minutes.

---

## Prerequisites

- **Zig Compiler** (0.11.0 or later)
- **System Libraries**: `lz4`, `xxhash`

### Installing Dependencies

**Ubuntu/Debian:**
```bash
sudo apt install liblz4-dev libxxhash-dev
```

**macOS:**
```bash
brew install lz4 xxhash
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/AmritRai1234/ZDB.git
cd ZDB
```

### Build the Library

```bash
zig build                   # Build library
zig build test              # Run tests
```

---

## Basic Usage

### Creating a Database

```zig
const std = @import("std");
const TurboDatabase = @import("turbo_database.zig").TurboDatabase;

pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();

    // Initialize database
    var db = try TurboDatabase.init(allocator, .{
        .path = "mydb.db",
        .batch_size = 64 * 1024,  // 64KB write buffer
        .sync_mode = .normal,     // fsync on flush
    });
    defer db.deinit();

    // Write data
    try db.put("user:1", "Alice");
    try db.put("user:2", "Bob");

    // Read data
    const value = try db.get("user:1", allocator);
    defer allocator.free(value);
    std.debug.print("Value: {s}\n", .{value});
}
```

### Zero-Copy Reads (Fastest)

```zig
// Method 1: getInto() - Zero allocation, copy to your buffer
var buffer: [1024]u8 = undefined;
const len = try db.getInto("user:1", &buffer);
const value = buffer[0..len];

// Method 2: getBorrowed() - Zero-copy, borrowed slice from mmap
const borrowed = try db.getBorrowed("user:1");
// Don't free borrowed! It points directly to memory-mapped storage
```

### Batch Operations

```zig
// Batch writes (much faster than individual puts)
const keys = [_][]const u8{ "key1", "key2", "key3" };
const values = [_][]const u8{ "val1", "val2", "val3" };
try db.putBatch(&keys, &values);

// Flush to disk
try db.flush();
```

---

## Build Commands

| Command | Description |
|---------|-------------|
| `zig build` | Build library |
| `zig build test` | Run unit tests |
| `zig build bench-turbo` | Performance benchmark |
| `zig build ycsb` | YCSB industry benchmark |
| `zig build build-wasm` | WebAssembly build |
| `zig build debug-db` | Debug tool |

---

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `path` | `[]const u8` | Required | Database file path |
| `batch_size` | `usize` | 64KB | Write buffer size |
| `sync_mode` | `SyncMode` | `.normal` | Disk sync strategy |
| `compression` | `bool` | `true` | Enable LZ4 compression |

### Sync Modes

- **`.none`** - No fsync (fastest, risk of data loss)
- **`.normal`** - Fsync on flush (balanced)
- **`.full`** - Fsync every write (safest, slowest)

---

## Next Steps

- [API Reference](API-Reference.md) - Complete API documentation
- [Architecture](Architecture.md) - Understand how ZDB works
- [Zero-Copy Performance](guides/Zero-Copy-Performance.md) - Maximize read performance
- [YCSB Benchmarks](benchmarks/YCSB-Benchmarks.md) - See performance results
