# 🔋 ZDB Wiki

**The Ultra-Fast Battery-First Database**

[![1.5x Faster](https://img.shields.io/badge/Performance-1.5x%20Faster%20than%20RocksDB-brightgreen)](benchmarks/YCSB-Benchmarks.md)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-blue)](Getting-Started.md)
[![Battery Optimized](https://img.shields.io/badge/Battery-Optimized-orange)](guides/Battery-First-Design.md)

---

## 📖 About ZDB

ZDB is a high-performance key-value database written in **Zig**, designed from the ground up with a unique philosophy: **optimize for battery life first, speed second**. It delivers excellent performance while being smart about power consumption.

### Key Highlights

| Metric | Value |
|--------|-------|
| **Write Speed** | 791K ops/sec |
| **Read Speed** | 4.9M ops/sec (zero-copy) |
| **vs RocksDB** | 1.5x faster |
| **Compression** | 40-70% space savings |
| **Binary Size** | ~100KB |

---

## 🗺️ Documentation Map

### Getting Started
- **[Getting Started](Getting-Started.md)** - Installation & first steps
- **[API Reference](API-Reference.md)** - Complete API documentation
- **[Architecture](Architecture.md)** - System design deep-dive

### Feature Guides
- **[Battery-First Design](guides/Battery-First-Design.md)** - Power optimization philosophy
- **[Power Management](guides/Power-Management.md)** - Adaptive power modes
- **[Compression](guides/Compression.md)** - LZ4/zstd compression
- **[Zero-Copy Performance](guides/Zero-Copy-Performance.md)** - Memory-mapped I/O
- **[Storage Engine](guides/Storage-Engine.md)** - WAL & SSTable internals

### Platform Integration
- **[iOS Integration](platforms/iOS-Integration.md)** - Swift FFI wrapper
- **[Android Integration](platforms/Android-Integration.md)** - Java FFI wrapper
- **[WebAssembly](platforms/WebAssembly.md)** - Browser/WASM usage
- **[C Header Reference](platforms/C-Header-Reference.md)** - C API documentation

### Benchmarks & Performance
- **[YCSB Benchmarks](benchmarks/YCSB-Benchmarks.md)** - Industry-standard benchmarks
- **[Performance Tuning](benchmarks/Performance-Tuning.md)** - Optimization guide
- **[Comparisons](benchmarks/Comparisons.md)** - vs SQLite, RocksDB

### Developer Resources
- **[Building](developer/Building.md)** - Build instructions
- **[Contributing](developer/Contributing.md)** - Contribution guidelines
- **[FAQ](developer/FAQ.md)** - Frequently asked questions
- **[Changelog](developer/Changelog.md)** - Version history

---

## ⚡ Quick Example

```zig
const TurboDatabase = @import("turbo_database.zig").TurboDatabase;

var db = try TurboDatabase.init(allocator, .{ .path = "mydb.db" });
defer db.deinit();

// Write
try db.put("user:123", "Alice");

// Zero-allocation read (fastest)
var buf: [1024]u8 = undefined;
const len = try db.getInto("user:123", &buf);
// buf[0..len] contains "Alice"

// Zero-copy read (borrowed from mmap)
const borrowed = try db.getBorrowed("user:123");
```

---

## 📜 License

| Use Case | License | Cost |
|----------|---------|------|
| Open source projects | Apache 2.0 | **Free** |
| Non-profit organizations | Apache 2.0 | **Free** |
| Educational/Academic | Apache 2.0 | **Free** |
| Personal projects | Apache 2.0 | **Free** |
| Commercial/For-profit | Commercial | Contact for pricing |

---

## 🔗 Links

- [GitHub Repository](https://github.com/AmritRai1234/ZDB)
- [Landing Page](../docs/index.html)
