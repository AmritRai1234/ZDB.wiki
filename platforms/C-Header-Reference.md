# C Header Reference

Low-level C API for ZDB (`zmdb.h`).

---

## Overview

The C API provides direct access to ZDB for:

- Custom language bindings
- Embedded systems
- Legacy codebases

---

## Header File

```c
#include "zmdb.h"
```

---

## Types

### Opaque Handles

```c
typedef struct zmdb_database zmdb_database_t;
typedef struct zmdb_transaction zmdb_transaction_t;
typedef struct zmdb_iterator zmdb_iterator_t;
```

### Error Codes

```c
typedef enum {
    ZMDB_OK = 0,
    ZMDB_ERROR_NOT_FOUND = 1,
    ZMDB_ERROR_CORRUPTION = 2,
    ZMDB_ERROR_INVALID_KEY = 3,
    ZMDB_ERROR_OUT_OF_MEMORY = 4,
    ZMDB_ERROR_IO = 5,
} zmdb_error_t;
```

### Configuration

```c
typedef struct {
    size_t cache_size;           // Cache size in bytes
    int compression_enabled;     // 0 = disabled, 1 = enabled
    int sync_mode;               // 0 = none, 1 = normal, 2 = full
} zmdb_config_t;
```

---

## Database Operations

### `zmdb_open`

Open or create a database.

```c
zmdb_error_t zmdb_open(
    const char* path,
    zmdb_config_t* config,
    zmdb_database_t** db
);
```

**Parameters:**
| Name | Description |
|------|-------------|
| `path` | Path to database file |
| `config` | Configuration (NULL for defaults) |
| `db` | Output: database handle |

**Example:**
```c
zmdb_database_t* db = NULL;
zmdb_config_t config = {
    .cache_size = 4 * 1024 * 1024,  // 4MB
    .compression_enabled = 1,
    .sync_mode = 1
};

zmdb_error_t err = zmdb_open("/path/to/db", &config, &db);
if (err != ZMDB_OK) {
    fprintf(stderr, "Failed to open database: %d\n", err);
    return;
}
```

### `zmdb_close`

Close the database.

```c
void zmdb_close(zmdb_database_t* db);
```

---

## Key-Value Operations

### `zmdb_put`

Store a key-value pair.

```c
zmdb_error_t zmdb_put(
    zmdb_database_t* db,
    const uint8_t* key,
    size_t key_len,
    const uint8_t* value,
    size_t value_len
);
```

**Example:**
```c
const char* key = "user:123";
const char* value = "Alice";
zmdb_error_t err = zmdb_put(db, 
    (uint8_t*)key, strlen(key),
    (uint8_t*)value, strlen(value));
```

### `zmdb_get`

Retrieve a value by key.

```c
zmdb_error_t zmdb_get(
    zmdb_database_t* db,
    const uint8_t* key,
    size_t key_len,
    uint8_t** value,      // Output: allocated buffer
    size_t* value_len     // Output: value length
);
```

> ⚠️ Caller must free the returned value with `zmdb_free()`!

**Example:**
```c
uint8_t* value = NULL;
size_t value_len = 0;

zmdb_error_t err = zmdb_get(db, 
    (uint8_t*)"user:123", 8,
    &value, &value_len);

if (err == ZMDB_OK) {
    printf("Value: %.*s\n", (int)value_len, value);
    zmdb_free(value);  // Don't forget!
}
```

### `zmdb_delete`

Delete a key.

```c
zmdb_error_t zmdb_delete(
    zmdb_database_t* db,
    const uint8_t* key,
    size_t key_len
);
```

### `zmdb_contains`

Check if key exists.

```c
int zmdb_contains(
    zmdb_database_t* db,
    const uint8_t* key,
    size_t key_len
);
```

**Returns:** 1 if exists, 0 if not.

### `zmdb_count`

Get total entry count.

```c
size_t zmdb_count(zmdb_database_t* db);
```

---

## Memory Management

### `zmdb_free`

Free memory allocated by ZDB.

```c
void zmdb_free(void* ptr);
```

**Important:** Use this for all pointers returned by `zmdb_get`.

---

## Transaction Operations

### `zmdb_begin_transaction`

Start a new transaction.

```c
zmdb_error_t zmdb_begin_transaction(
    zmdb_database_t* db,
    zmdb_transaction_t** tx
);
```

### `zmdb_transaction_put`

Put within a transaction.

```c
zmdb_error_t zmdb_transaction_put(
    zmdb_transaction_t* tx,
    const uint8_t* key,
    size_t key_len,
    const uint8_t* value,
    size_t value_len
);
```

### `zmdb_transaction_delete`

Delete within a transaction.

```c
zmdb_error_t zmdb_transaction_delete(
    zmdb_transaction_t* tx,
    const uint8_t* key,
    size_t key_len
);
```

### `zmdb_transaction_commit`

Commit the transaction.

```c
zmdb_error_t zmdb_transaction_commit(zmdb_transaction_t* tx);
```

### `zmdb_transaction_rollback`

Rollback the transaction.

```c
void zmdb_transaction_rollback(zmdb_transaction_t* tx);
```

**Example:**
```c
zmdb_transaction_t* tx = NULL;
zmdb_begin_transaction(db, &tx);

zmdb_transaction_put(tx, key1, key1_len, val1, val1_len);
zmdb_transaction_put(tx, key2, key2_len, val2, val2_len);

zmdb_error_t err = zmdb_transaction_commit(tx);
if (err != ZMDB_OK) {
    zmdb_transaction_rollback(tx);
}
```

---

## Iterator Operations

### `zmdb_iterator_create`

Create a range iterator.

```c
zmdb_error_t zmdb_iterator_create(
    zmdb_database_t* db,
    const uint8_t* start,
    size_t start_len,
    const uint8_t* end,
    size_t end_len,
    zmdb_iterator_t** iter
);
```

### `zmdb_iterator_next`

Advance iterator and get current entry.

```c
int zmdb_iterator_next(
    zmdb_iterator_t* iter,
    uint8_t** key,
    size_t* key_len,
    uint8_t** value,
    size_t* value_len
);
```

**Returns:** 1 if valid entry, 0 if exhausted.

### `zmdb_iterator_destroy`

Destroy iterator.

```c
void zmdb_iterator_destroy(zmdb_iterator_t* iter);
```

**Example:**
```c
zmdb_iterator_t* iter = NULL;
zmdb_iterator_create(db, 
    (uint8_t*)"user:", 5,
    (uint8_t*)"user:\xff", 6,
    &iter);

uint8_t *key, *value;
size_t key_len, value_len;

while (zmdb_iterator_next(iter, &key, &key_len, &value, &value_len)) {
    printf("Key: %.*s, Value: %.*s\n",
           (int)key_len, key,
           (int)value_len, value);
}

zmdb_iterator_destroy(iter);
```

---

## Complete Example

```c
#include <stdio.h>
#include <string.h>
#include "zmdb.h"

int main() {
    zmdb_database_t* db = NULL;
    zmdb_config_t config = {
        .cache_size = 4 * 1024 * 1024,
        .compression_enabled = 1,
        .sync_mode = 1
    };
    
    // Open
    if (zmdb_open("test.db", &config, &db) != ZMDB_OK) {
        fprintf(stderr, "Failed to open database\n");
        return 1;
    }
    
    // Write
    const char* key = "hello";
    const char* value = "world";
    zmdb_put(db, (uint8_t*)key, strlen(key), 
             (uint8_t*)value, strlen(value));
    
    // Read
    uint8_t* result = NULL;
    size_t result_len = 0;
    if (zmdb_get(db, (uint8_t*)key, strlen(key), 
                 &result, &result_len) == ZMDB_OK) {
        printf("Value: %.*s\n", (int)result_len, result);
        zmdb_free(result);
    }
    
    // Count
    printf("Total entries: %zu\n", zmdb_count(db));
    
    // Close
    zmdb_close(db);
    return 0;
}
```

---

## Related

- [iOS Integration](iOS-Integration.md) - Swift wrapper (uses this API)
- [Android Integration](Android-Integration.md) - Java/JNI wrapper
- [API Reference](../API-Reference.md) - Native Zig API
