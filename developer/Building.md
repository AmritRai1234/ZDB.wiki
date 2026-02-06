# Building ZDB

Complete build instructions for all platforms.

---

## Prerequisites

### Zig Compiler

Install Zig 0.11.0 or later:

```bash
# Linux
wget https://ziglang.org/download/0.11.0/zig-linux-x86_64-0.11.0.tar.xz
tar xf zig-linux-x86_64-0.11.0.tar.xz
export PATH=$PATH:$PWD/zig-linux-x86_64-0.11.0

# macOS
brew install zig

# Windows
scoop install zig
```

### System Libraries

**Ubuntu/Debian:**
```bash
sudo apt install liblz4-dev libxxhash-dev
```

**macOS:**
```bash
brew install lz4 xxhash
```

**Fedora/RHEL:**
```bash
sudo dnf install lz4-devel xxhash-devel
```

---

## Build Commands

| Command | Description |
|---------|-------------|
| `zig build` | Build library |
| `zig build test` | Run unit tests |
| `zig build bench-turbo` | Performance benchmark |
| `zig build bench-hybrid` | Hybrid architecture benchmark |
| `zig build bench-zerocopy` | Zero-copy benchmark |
| `zig build ycsb` | YCSB industry benchmark |
| `zig build build-wasm` | WebAssembly build |
| `zig build debug-db` | Debug database tool |
| `zig build persist-test` | Persistence test |

---

## Platform Builds

### Native Library

```bash
zig build
# Output: zig-out/lib/libzmdb.a
```

### WebAssembly

```bash
zig build build-wasm
# Output: zig-out/wasm/zmdb.wasm
```

### iOS

```bash
./build_ios.sh
# Output: zig-out/lib/libzmdb.a (arm64)
```

### Android

```bash
./build_android.sh
# Output: zig-out/lib/{arch}/libzmdb.so
```

---

## Build Modes

### Debug (Default)

```bash
zig build
```

- Full debug symbols
- Runtime safety checks
- Slow but debuggable

### Release Fast

```bash
zig build -Doptimize=ReleaseFast
```

- Maximum performance
- No debug info
- No safety checks

### Release Safe

```bash
zig build -Doptimize=ReleaseSafe
```

- Good performance
- Runtime safety checks
- Recommended for production

### Release Small

```bash
zig build -Doptimize=ReleaseSmall
```

- Minimal binary size
- For embedded systems

---

## Running Tests

### All Tests

```bash
zig build test
```

### Specific Test

```bash
zig test src/turbo_database.zig
```

### Verbose Output

```bash
zig build test -- --summary all
```

---

## Running Benchmarks

### TurboDatabase Benchmark

```bash
zig build bench-turbo
./zig-out/bin/bench_turbo
```

### YCSB Benchmark

```bash
zig build ycsb
./zig-out/bin/ycsb_bench
```

### RocksDB Comparison

```bash
# Build RocksDB benchmark
cd bench
gcc -O3 rocksdb_bench.c -o rocksdb_bench -lrocksdb
./rocksdb_bench
```

---

## Development Workflow

### 1. Make Changes

Edit source files in `src/`.

### 2. Run Tests

```bash
zig build test
```

### 3. Check Performance

```bash
zig build bench-turbo
```

### 4. Format Code

```bash
zig fmt src/
```

---

## Project Structure

```
ZDB/
├── src/
│   ├── turbo_database.zig   # Main database
│   ├── turbo_index.zig      # Lock-free index
│   ├── power.zig            # Power management
│   ├── compression_lz4.zig  # LZ4 compression
│   ├── sstable.zig          # SSTable storage
│   ├── bloom.zig            # Bloom filters
│   └── ...
├── ffi/
│   ├── zmdb.h               # C header
│   ├── ZMDB.swift           # Swift wrapper
│   └── ZMDB.java            # Java wrapper
├── wasm/
│   ├── turbo_zmdb.js        # JS wrapper
│   └── index.html           # Demo
├── bench/
│   └── rocksdb_bench.c      # RocksDB comparison
├── docs/
│   └── index.html           # Landing page
└── build.zig                # Build configuration
```

---

## Troubleshooting

### "lz4.h not found"

Install LZ4 development headers:
```bash
sudo apt install liblz4-dev  # Ubuntu
brew install lz4             # macOS
```

### "xxhash not found"

Install xxhash:
```bash
sudo apt install libxxhash-dev  # Ubuntu
brew install xxhash             # macOS
```

### Zig Version Issues

Ensure you have Zig 0.11.0+:
```bash
zig version
```

---

## Related

- [Getting Started](../Getting-Started.md) - Quick start guide
- [Contributing](Contributing.md) - Contribution guidelines
