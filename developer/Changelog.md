# Changelog

All notable changes to ZDB.

---

## [Unreleased]

### Planned
- LSM tree integration for range queries
- Columnar storage for cold data
- Automatic tiering

---

## [0.1.0] - 2026-02-06

### Added

**Core Features**
- TurboDatabase with high-performance key-value operations
- Zero-copy reads via `getBorrowed()` (4.9M ops/sec)
- Zero-allocation reads via `getInto()` (3.8M ops/sec)
- Batch operations: `putBatch()`, `getBatchInto()`
- LZ4 compression with adaptive levels
- Write-Ahead Log (WAL) for durability

**Battery-First Design**
- PowerManager with 5 power modes
- Thermal awareness
- Charging detection
- Adaptive compression and batching

**Performance**
- TurboIndex: 64-shard lock-free hash table
- Memory-mapped I/O for zero-copy reads
- 791K writes/sec, 4.9M reads/sec

**Platform Support**
- Native Zig library
- iOS (Swift wrapper)
- Android (Java wrapper)
- WebAssembly (JavaScript wrapper)
- C header for custom bindings

**Benchmarks**
- YCSB benchmark implementation
- RocksDB comparison benchmark
- 1.5x faster than RocksDB

**Documentation**
- Comprehensive wiki
- API reference
- Platform integration guides
- Performance tuning guide

### Performance Results

| Benchmark | Result |
|-----------|--------|
| Write throughput | 791K ops/sec |
| Read (zero-copy) | 4.9M ops/sec |
| vs RocksDB | 1.5x faster |
| Compression | 40-70% savings |

---

## Roadmap

### v0.2.0 (Planned)
- [ ] SSTable integration
- [ ] Range query support
- [ ] Improved compression (60-80%)
- [ ] Background compaction

### v0.3.0 (Planned)
- [ ] Columnar storage
- [ ] Analytics queries
- [ ] Cold data optimization

### v1.0.0 (Planned)
- [ ] Production-ready stability
- [ ] Full hybrid architecture
- [ ] Automatic tiering
- [ ] Complete documentation

---

## Version History

| Version | Date | Highlights |
|---------|------|------------|
| 0.1.0 | 2026-02-06 | Initial release |

---

## Contributing

See [Contributing Guide](Contributing.md) for how to help improve ZDB.
