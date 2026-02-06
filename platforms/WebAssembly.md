# WebAssembly

Run ZDB in the browser or Node.js with WebAssembly.

---

## Overview

ZDB compiles to WebAssembly via the `TurboZMDB.js` wrapper, providing:

- **In-browser database** for web apps
- **Node.js support** for server-side
- **27x faster writes** using sharded storage

---

## Quick Start

### Browser

```html
<script src="turbo_zmdb.js"></script>
<script>
async function main() {
    // Load WASM module
    const db = await TurboZMDB.load('./zmdb.wasm');
    await db.open();
    
    // Write
    await db.put('user:123', 'Alice');
    
    // Read
    const value = await db.get('user:123');
    console.log('Value:', value);  // "Alice"
    
    // Close
    db.close();
}
main();
</script>
```

### Node.js

```javascript
const TurboZMDB = require('./turbo_zmdb.js');

async function main() {
    const db = await TurboZMDB.load('./zmdb.wasm');
    await db.open();
    
    await db.put('key', 'value');
    const value = await db.get('key');
    
    db.close();
}
main();
```

---

## Building WASM

```bash
cd /path/to/ZDB
zig build build-wasm
```

Output files:
- `zig-out/wasm/zmdb.wasm` - WebAssembly binary
- `wasm/turbo_zmdb.js` - JavaScript wrapper

---

## TurboZMDB API

### Static Methods

#### `TurboZMDB.load(wasmPath) → Promise<TurboZMDB>`

Load and initialize the WASM module.

```javascript
const db = await TurboZMDB.load('./zmdb.wasm');
```

### Instance Methods

#### `open() → Promise<void>`

Create and open a new database.

```javascript
await db.open();
```

#### `close()`

Close the database and release resources.

```javascript
db.close();
```

#### `put(key, value) → Promise<void>`

Store a key-value pair.

```javascript
await db.put('user:123', 'Alice');
await db.put('binary:key', new Uint8Array([1, 2, 3]));
```

#### `get(key, asString = true) → Promise<string | Uint8Array | null>`

Retrieve a value by key.

```javascript
const value = await db.get('user:123');           // Returns string
const bytes = await db.get('binary:key', false);  // Returns Uint8Array
```

#### `delete(key) → Promise<boolean>`

Delete a key.

```javascript
const deleted = await db.delete('user:123');
```

#### `contains(key) → Promise<boolean>`

Check if key exists.

```javascript
if (await db.contains('user:123')) {
    console.log('User exists');
}
```

#### `count() → Promise<number>`

Get total entry count.

```javascript
const count = await db.count();
```

#### `getStats() → Promise<Object>`

Get database statistics.

```javascript
const stats = await db.getStats();
console.log(stats);
// { totalKeys: 1000, totalReads: 5000, totalWrites: 2000 }
```

#### `putBatch(entries) → Promise<void>`

Batch insert entries.

```javascript
await db.putBatch([
    { key: 'k1', value: 'v1' },
    { key: 'k2', value: 'v2' },
    { key: 'k3', value: 'v3' }
]);
```

#### `benchmark(numOps = 10000) → Promise<Object>`

Run performance benchmark.

```javascript
const results = await db.benchmark(10000);
console.log(results);
// {
//   numOperations: 10000,
//   writeTimeMs: 125,
//   writesPerSecond: 80000,
//   readTimeMs: 50,
//   readsPerSecond: 200000,
//   containsTimeMs: 45,
//   containsPerSecond: 222222
// }
```

---

## Example: React App

```jsx
import { useState, useEffect } from 'react';

function App() {
    const [db, setDb] = useState(null);
    const [users, setUsers] = useState([]);
    
    useEffect(() => {
        async function initDB() {
            const database = await window.TurboZMDB.load('/zmdb.wasm');
            await database.open();
            setDb(database);
        }
        initDB();
        
        return () => {
            if (db) db.close();
        };
    }, []);
    
    const addUser = async (name) => {
        const id = Date.now().toString();
        await db.put(`user:${id}`, name);
        setUsers([...users, { id, name }]);
    };
    
    return (
        <div>
            <h1>ZDB Demo</h1>
            <button onClick={() => addUser('Alice')}>Add User</button>
            <ul>
                {users.map(u => <li key={u.id}>{u.name}</li>)}
            </ul>
        </div>
    );
}
```

---

## Interactive Demo

An interactive demo is included:

```bash
cd /path/to/ZDB/wasm
python3 -m http.server 8000
```

Then open http://localhost:8000/turbo_demo.html

---

## Performance

### Browser Benchmarks

```
TurboZMDB Browser Performance (10,000 ops)
------------------------------------------
Writes:    80,000 ops/sec
Reads:    200,000 ops/sec
Contains: 220,000 ops/sec
```

### Comparison

| Operation | TurboZMDB | IndexedDB |
|-----------|-----------|-----------|
| Write | 80K/sec | 3K/sec |
| Read | 200K/sec | 10K/sec |

**27x faster writes!**

---

## Limitations

- **No persistence**: Data is in-memory only
- **Memory limit**: Browser WASM memory constraints
- **No zero-copy**: WASM memory model requires copies

---

## Related

- [iOS Integration](iOS-Integration.md) - Native iOS
- [Android Integration](Android-Integration.md) - Native Android
- [Getting Started](../Getting-Started.md) - Native Zig usage
