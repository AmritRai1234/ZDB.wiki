# Contributing to ZDB

Thank you for your interest in contributing to ZDB!

---

## Getting Started

### 1. Fork the Repository

Fork [ZDB on GitHub](https://github.com/AmritRai1234/ZDB).

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/ZDB.git
cd ZDB
```

### 3. Set Up Development Environment

```bash
# Install dependencies
sudo apt install liblz4-dev libxxhash-dev  # Ubuntu

# Build and test
zig build test
```

---

## Development Workflow

### 1. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

- Write clean, idiomatic Zig code
- Follow existing code style
- Add tests for new functionality

### 3. Run Tests

```bash
zig build test
```

### 4. Check Performance

```bash
zig build bench-turbo
```

Ensure no performance regressions.

### 5. Format Code

```bash
zig fmt src/
```

### 6. Commit

```bash
git add .
git commit -m "feat: add new feature description"
```

Use conventional commit messages:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `refactor:` Refactoring
- `test:` Adding tests
- `perf:` Performance improvement

### 7. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

---

## Code Style

### Naming Conventions

| Type | Style | Example |
|------|-------|---------|
| Functions | camelCase | `getBorrowed` |
| Types | PascalCase | `TurboDatabase` |
| Constants | SCREAMING_SNAKE | `MAX_KEY_SIZE` |
| Variables | snake_case | `write_buffer` |

### Documentation

Add doc comments for public APIs:

```zig
/// Get value for key (zero-copy when possible).
/// 
/// Returns a borrowed slice from memory-mapped storage.
/// DO NOT free the returned slice!
pub fn getBorrowed(self: *TurboDatabase, key: []const u8) ![]const u8 {
    // ...
}
```

### Error Handling

- Use Zig's error union types
- Provide meaningful error names
- Handle all errors explicitly

```zig
pub const Error = error{
    NotFound,
    InvalidKey,
    BufferTooSmall,
};

fn get(key: []const u8) Error![]const u8 {
    if (key.len == 0) return error.InvalidKey;
    // ...
}
```

---

## Testing Guidelines

### Unit Tests

Add tests in the same file:

```zig
test "put and get work correctly" {
    var db = try TurboDatabase.init(std.testing.allocator, .{...});
    defer db.deinit();
    
    try db.put("key", "value");
    const result = try db.getBorrowed("key");
    
    try std.testing.expectEqualStrings("value", result);
}
```

### Benchmark Tests

For performance-critical code:

```zig
test "benchmark zero-copy reads" {
    var timer = try std.time.Timer.start();
    
    for (0..100000) |_| {
        _ = try db.getBorrowed("key");
    }
    
    const elapsed = timer.read();
    // Performance assertion
}
```

---

## Pull Request Guidelines

### PR Checklist

- [ ] Code follows style guidelines
- [ ] Tests pass (`zig build test`)
- [ ] No performance regressions (`zig build bench-turbo`)
- [ ] Documentation updated if needed
- [ ] Commit messages follow convention

### PR Description

Include:
- What the change does
- Why it's needed
- How it was tested
- Any breaking changes

---

## Issue Guidelines

### Bug Reports

Include:
1. Zig version (`zig version`)
2. Operating system
3. Steps to reproduce
4. Expected vs actual behavior
5. Minimal reproduction code

### Feature Requests

Include:
1. Use case description
2. Proposed API/solution
3. Alternatives considered

---

## Areas for Contribution

### Good First Issues

- Documentation improvements
- Additional tests
- Code comments

### Intermediate

- Performance optimizations
- New platform bindings
- Benchmark improvements

### Advanced

- SSTable implementation
- Columnar storage
- Transaction improvements

---

## Communication

- **GitHub Issues**: Bug reports, feature requests
- **Pull Requests**: Code contributions
- **Discussions**: General questions

---

## License

By contributing, you agree that your contributions will be licensed under the project's [dual license](../LICENSE) (Apache 2.0 for non-commercial use).

---

## Thank You!

Every contribution, no matter how small, helps make ZDB better!
