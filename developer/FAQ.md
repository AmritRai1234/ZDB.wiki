# FAQ

Frequently asked questions about ZDB.

---

## General

### What is ZDB?

ZDB is a high-performance key-value database written in Zig, optimized for battery life and mobile devices.

### Why "battery-first"?

Traditional databases optimize for raw speed, causing constant disk I/O and CPU usage. ZDB optimizes for:
1. Minimal wake-ups (99% fewer than SQLite)
2. Adaptive power modes
3. Thermal awareness

This makes apps more battery-friendly.

### What's the performance?

- **Writes**: 791K ops/sec
- **Reads**: 4.9M ops/sec (zero-copy)
- **1.5x faster** than RocksDB on YCSB benchmarks

---

## Usage

### When should I use ZDB?

✅ **Good for:**
- Mobile apps (iOS, Android)
- Battery-powered devices
- IoT/embedded systems
- WebAssembly applications
- High-performance caching
- Key-value workloads

❌ **Not ideal for:**
- Complex SQL queries (use SQLite)
- Graph data
- Full-text search

### How do I choose between get(), getBorrowed(), and getInto()?

| Method | Use When |
|--------|----------|
| `getBorrowed()` | Read-only, short-lived access, maximum speed |
| `getInto()` | Reusing buffers in loops, stack allocation |
| `get()` | Need ownership, simple convenience |

### What's the maximum key/value size?

- **Key**: 255 bytes
- **Value**: Unlimited (but compression optimal for <1MB)

### Is ZDB thread-safe?

Yes! ZDB supports:
- Multiple concurrent readers
- Single exclusive writer
- Lock-free index lookups

---

## Technical

### Why Zig?

- **Zero-cost abstractions**
- **Cross-compilation** to any platform
- **No hidden allocations**
- **C interoperability** for FFI
- **Modern, safe language**

### How does compression work?

ZDB uses LZ4 compression:
- Automatically applied for values >128 bytes
- Adaptive levels based on power mode
- 40-60% space savings typical

### What's the file format?

ZDB uses:
1. **WAL (Write-Ahead Log)**: Append-only for durability
2. **TurboIndex**: Lock-free hash table for lookups
3. **SSTables**: Sorted files for range queries (v0.2+)

### How does zero-copy work?

ZDB memory-maps the WAL file. `getBorrowed()` returns a pointer directly into the mapped region—no copying or allocation.

---

## Troubleshooting

### "NotFound" error but key exists

1. Call `db.flush()` to ensure writes are visible
2. Check key spelling (keys are case-sensitive)
3. Verify database path is correct

### Performance is slower than expected

1. Use `getBorrowed()` or `getInto()` instead of `get()`
2. Use `putBatch()` for multiple writes
3. Increase `batch_size` in config
4. Check sync mode (`.none` is fastest)

### Database file keeps growing

ZDB appends to WAL. Compaction (v0.2+) will automatically clean up old entries.

For now, periodically:
1. Export all keys
2. Create new database
3. Import keys

### WASM module won't load

1. Serve files from HTTP (not file://)
2. Check WASM file path
3. Verify browser supports WebAssembly

---

## Comparison

### ZDB vs SQLite?

| Aspect | ZDB | SQLite |
|--------|-----|--------|
| Data model | Key-value | Relational |
| Speed | Faster (KV ops) | Slower (KV ops) |
| Battery | 99% fewer wake-ups | Standard |
| Features | Simple | Full SQL |

Use ZDB for key-value, SQLite for relational data.

### ZDB vs RocksDB?

| Aspect | ZDB | RocksDB |
|--------|-----|---------|
| Speed | 1.5x faster | Baseline |
| Battery | Optimized | Not optimized |
| Size | ~100 KB | 10-20 MB |
| Range queries | v0.2 | Yes |

Use ZDB for mobile/embedded, RocksDB for servers.

---

## Roadmap

### What's coming in v0.2?

- **LSM tree integration**
- **Range queries**
- **Better compression** (60-80%)

### What's coming in v1.0?

- **Production-ready stability**
- **Full hybrid architecture**
- **Automatic tiering**

---

## Support

### How do I report a bug?

Open a GitHub issue with:
1. Zig version
2. OS
3. Steps to reproduce
4. Expected vs actual behavior

### How do I request a feature?

Open a GitHub issue describing:
1. Your use case
2. Proposed solution
3. Why it matters

---

## License

### Can I use ZDB in my commercial app?

Yes, but you need a commercial license. Contact for pricing.

### Can I use ZDB in open source?

Yes! Free under Apache 2.0 for:
- Open source projects
- Non-profits
- Educational use
- Personal projects
