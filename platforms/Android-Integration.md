# Android Integration

Use ZDB in your Android app via JNI.

---

## Prerequisites

- Android Studio
- NDK installed
- ZDB shared library

---

## Building for Android

### Build the Library

```bash
cd /path/to/ZDB
./build_android.sh
```

This produces native libraries for each architecture:
- `zig-out/lib/armeabi-v7a/libzmdb.so`
- `zig-out/lib/arm64-v8a/libzmdb.so`
- `zig-out/lib/x86/libzmdb.so`
- `zig-out/lib/x86_64/libzmdb.so`

---

## Project Setup

### 1. Add Native Libraries

Copy libraries to your project:

```
app/src/main/jniLibs/
├─ armeabi-v7a/
│  └─ libzmdb.so
├─ arm64-v8a/
│  └─ libzmdb.so
├─ x86/
│  └─ libzmdb.so
└─ x86_64/
   └─ libzmdb.so
```

### 2. Add Java Wrapper

Copy `ffi/ZMDB.java` to your project:

```
app/src/main/java/com/yourapp/
└─ ZMDB.java
```

---

## Java API

### Basic Usage

```java
import com.yourapp.ZMDB;

public class MyActivity extends AppCompatActivity {
    private ZMDB db;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // Get database path
        String dbPath = getFilesDir().getAbsolutePath() + "/app.db";
        
        // Open database
        db = new ZMDB();
        int result = db.open(dbPath, true, 1);  // compression, sync_mode
        
        if (result != 0) {
            Log.e("ZMDB", "Failed to open database: " + result);
            return;
        }
        
        // Write data
        db.put("user:123", "Alice");
        
        // Read data
        String value = db.get("user:123");
        Log.d("ZMDB", "Value: " + value);  // "Alice"
    }
    
    @Override
    protected void onDestroy() {
        if (db != null) {
            db.close();
        }
        super.onDestroy();
    }
}
```

---

## ZMDB Class

### Constructor

```java
public ZMDB()
```

### Methods

```java
// Open database
// Returns 0 on success, error code otherwise
int open(String path, boolean compression, int syncMode)

// Close database
void close()

// Write key-value pair
// Returns 0 on success
int put(String key, String value)

// Read value
// Returns null if not found
String get(String key)

// Delete key
// Returns 0 on success
int delete(String key)

// Check existence
boolean contains(String key)

// Get entry count
long count()
```

### Sync Modes

| Value | Mode | Description |
|-------|------|-------------|
| 0 | None | No fsync (fastest) |
| 1 | Normal | Fsync on flush |
| 2 | Full | Fsync every write |

---

## Error Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Not found |
| 2 | Corruption |
| 3 | Invalid key |
| 4 | Out of memory |
| 5 | I/O error |

---

## Kotlin Example

```kotlin
class ZMDBWrapper private constructor() {
    private val db = ZMDB()
    private var isOpen = false
    
    companion object {
        @Volatile
        private var instance: ZMDBWrapper? = null
        
        fun getInstance(context: Context): ZMDBWrapper {
            return instance ?: synchronized(this) {
                instance ?: ZMDBWrapper().also { wrapper ->
                    val path = context.filesDir.absolutePath + "/app.db"
                    val result = wrapper.db.open(path, true, 1)
                    if (result == 0) {
                        wrapper.isOpen = true
                        instance = wrapper
                    } else {
                        throw RuntimeException("Failed to open ZMDB: $result")
                    }
                }
            }
        }
    }
    
    fun put(key: String, value: String): Boolean {
        return db.put(key, value) == 0
    }
    
    fun get(key: String): String? {
        return db.get(key)
    }
    
    fun delete(key: String): Boolean {
        return db.delete(key) == 0
    }
    
    fun contains(key: String): Boolean {
        return db.contains(key)
    }
    
    fun close() {
        if (isOpen) {
            db.close()
            isOpen = false
        }
    }
}
```

### Usage

```kotlin
// In Application class
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        ZMDBWrapper.getInstance(this)
    }
}

// In Activity/Fragment
val db = ZMDBWrapper.getInstance(context)
db.put("user:123", "Alice")
val value = db.get("user:123")  // "Alice"
```

---

## Best Practices

### 1. Singleton Pattern

```java
public class DatabaseProvider {
    private static ZMDB instance;
    
    public static synchronized ZMDB getInstance(Context context) {
        if (instance == null) {
            instance = new ZMDB();
            String path = context.getFilesDir() + "/app.db";
            instance.open(path, true, 1);
        }
        return instance;
    }
}
```

### 2. Background Operations

```java
// Use background thread for writes
ExecutorService executor = Executors.newSingleThreadExecutor();

executor.submit(() -> {
    db.put("key", "value");
});
```

### 3. Lifecycle Management

```java
// In Application class
@Override
public void onTerminate() {
    DatabaseProvider.getInstance(this).close();
    super.onTerminate();
}
```

---

## ProGuard Rules

Add to `proguard-rules.pro`:

```proguard
-keep class com.yourapp.ZMDB { *; }
-keepclassmembers class com.yourapp.ZMDB {
    native <methods>;
}
```

---

## Related

- [iOS Integration](iOS-Integration.md) - Swift wrapper
- [C Header Reference](C-Header-Reference.md) - Low-level API
- [Battery-First Design](../guides/Battery-First-Design.md) - Mobile optimization
