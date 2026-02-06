# iOS Integration

Use ZDB in your iOS app with the Swift wrapper.

---

## Prerequisites

- Xcode 14+
- iOS 13+
- ZDB static library (`libzmdb.a`)

---

## Building for iOS

### Build the Library

```bash
cd /path/to/ZDB
./build_ios.sh
```

This produces:
- `zig-out/lib/libzmdb.a` - Static library
- `ffi/zmdb.h` - C header
- `ffi/ZMDB.swift` - Swift wrapper

---

## Xcode Integration

### 1. Add Files to Project

1. Drag `libzmdb.a` to your project
2. Add `zmdb.h` to the project
3. Add `ZMDB.swift` to your Swift sources

### 2. Create Bridging Header

If you don't have one, create `YourApp-Bridging-Header.h`:

```objc
#import "zmdb.h"
```

### 3. Link Library

In Build Settings:
- Add `libzmdb.a` to "Link Binary With Libraries"
- Add library search path if needed

---

## Swift API

### Basic Usage

```swift
import Foundation

// Create database
let docsPath = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
let dbPath = docsPath.appendingPathComponent("myapp.db").path

do {
    let db = try ZMDBDatabase(path: dbPath)
    
    // Write data
    try db.put(key: "user:123".data(using: .utf8)!,
               value: "Alice".data(using: .utf8)!)
    
    // Read data
    let data = try db.get(key: "user:123".data(using: .utf8)!)
    let value = String(data: data, encoding: .utf8)!
    print("Value: \(value)")  // "Alice"
    
} catch {
    print("Database error: \(error)")
}
```

### Configuration

```swift
let config = ZMDBConfig()
config.cacheSize = 8 * 1024 * 1024  // 8MB cache
config.compressionEnabled = true
config.syncMode = 1  // 0=none, 1=normal, 2=full

let db = try ZMDBDatabase(path: dbPath, config: config)
```

---

## ZMDBDatabase Class

### Initialization

```swift
// Default config
init(path: String) throws

// Custom config
init(path: String, config: ZMDBConfig) throws
```

### Operations

```swift
// Write
func put(key: Data, value: Data) throws

// Read
func get(key: Data) throws -> Data

// Delete
func delete(key: Data) throws

// Check existence
func contains(key: Data) -> Bool

// Count entries
var count: Int { get }
```

---

## Error Handling

```swift
public enum ZMDBError: Error {
    case notFound
    case corruption
    case invalidKey
    case outOfMemory
    case ioError
    case unknown(Int32)
}

do {
    let value = try db.get(key: key)
} catch ZMDBError.notFound {
    print("Key not found")
} catch ZMDBError.ioError {
    print("I/O error occurred")
} catch {
    print("Unexpected error: \(error)")
}
```

---

## SwiftUI Example

```swift
import SwiftUI

class AppDatabase: ObservableObject {
    private var db: ZMDBDatabase?
    @Published var isReady = false
    
    init() {
        openDatabase()
    }
    
    private func openDatabase() {
        let path = FileManager.default
            .urls(for: .documentDirectory, in: .userDomainMask)[0]
            .appendingPathComponent("app.db").path
        
        do {
            db = try ZMDBDatabase(path: path)
            isReady = true
        } catch {
            print("Failed to open database: \(error)")
        }
    }
    
    func saveUser(_ user: User) {
        guard let db = db else { return }
        
        let key = "user:\(user.id)".data(using: .utf8)!
        let value = try? JSONEncoder().encode(user)
        
        if let value = value {
            try? db.put(key: key, value: value)
        }
    }
    
    func loadUser(id: String) -> User? {
        guard let db = db else { return nil }
        
        let key = "user:\(id)".data(using: .utf8)!
        guard let data = try? db.get(key: key) else { return nil }
        
        return try? JSONDecoder().decode(User.self, from: data)
    }
}

struct ContentView: View {
    @StateObject var db = AppDatabase()
    
    var body: some View {
        if db.isReady {
            Text("Database ready!")
        } else {
            ProgressView()
        }
    }
}
```

---

## Best Practices

### 1. Thread Safety

ZDB is thread-safe, but use a singleton:

```swift
class DatabaseManager {
    static let shared = DatabaseManager()
    
    private let db: ZMDBDatabase
    private let queue = DispatchQueue(label: "com.app.db")
    
    private init() {
        // Initialize once
        db = try! ZMDBDatabase(path: dbPath)
    }
    
    func write(_ operations: @escaping (ZMDBDatabase) -> Void) {
        queue.async {
            operations(self.db)
        }
    }
}
```

### 2. Background Writes

```swift
DispatchQueue.global(qos: .background).async {
    try? db.put(key: key, value: value)
}
```

### 3. Batch Operations

```swift
// Collect writes, then batch
var batch: [(Data, Data)] = []

for item in items {
    batch.append((keyFor(item), valueFor(item)))
}

queue.async {
    for (key, value) in batch {
        try? self.db.put(key: key, value: value)
    }
}
```

---

## Related

- [Android Integration](Android-Integration.md) - Java wrapper
- [C Header Reference](C-Header-Reference.md) - Low-level API
- [Battery-First Design](../guides/Battery-First-Design.md) - Mobile optimization
