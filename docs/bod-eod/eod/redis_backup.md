redis_cache_backup_and_deletion.py

---

### 1️⃣ Purpose and Business Intent

`redis_cache_backup_and_deletion.py` is a **maintenance and data-safety utility script**
designed to **safely back up Redis cache data and then delete selected keys**.
It is primarily used during **BOD/EOD cleanup**, environment resets, or
controlled cache invalidation operations.

Its main goals are to:
- Create a **recoverable backup** of Redis keys before deletion
- Safely delete Redis keys matching a given pattern
- Optionally delete a Redis configuration file (**high-risk operation**)

> ⚠️ This script performs **destructive operations**.  
> Incorrect usage can result in **permanent data loss**.

---

### 2️⃣ Scope of Operations

The script performs **three distinct operations**, in strict sequence:

1. **Backup Redis keys** to a JSON file  
2. **Delete Redis keys** matching a pattern  
3. *(Optional)* Delete a Redis configuration file from disk  

If the backup step fails, **no deletion is performed**.

---

### 3️⃣ Execution Context

The script is implemented as a **standalone CLI utility** and is executed:

- Manually by operations or engineering teams
- As part of controlled BOD/EOD cleanup procedures
- During environment resets or recovery workflows

It is **not designed to run automatically on a schedule**
without human oversight.

---

### 4️⃣ Redis as the Primary Dependency

All operations revolve around  
:contentReference[oaicite:1]{index=1}

Redis is used as:
- A cache store
- A temporary persistence layer
- A time-series metrics store (in other scripts)

This script directly manipulates Redis keys and values.

---

### 5️⃣ Input Contract (CLI Arguments)

| Argument | Required | Description |
|--------|----------|-------------|
| `--host` | ❌ | Redis host (default: localhost) |
| `--port` | ❌ | Redis port (default: 6379) |
| `--password` | ❌ | Redis password (optional) |
| `--key_pattern` | ✅ | Redis key pattern to backup & delete |
| `--backup_file` | ❌ | Backup file name (auto-generated if omitted) |
| `--delete_config_path` | ❌ | Path to Redis config file (**dangerous**) |

---

### 6️⃣ Backup Operation (Critical Safety Step)

Before deleting any keys, the script **backs up Redis data**.

#### 6.1 Key Discovery

- Uses `SCAN` via `scan_iter`
- Avoids blocking Redis
- Supports wildcard patterns (e.g. `PROCESSES*`, `*`)

---

#### 6.2 Supported Redis Data Types

The script explicitly supports:

| Redis Type | Handling |
|----------|----------|
| `string` | Stored directly |
| `hash` | Each field stored separately |
| `list` | Full list preserved |
| `set` | Full set preserved |
| `zset` | Member + score preserved |

Unsupported types are skipped safely.

---

#### 6.3 Binary-Safe Backup (Important)

Redis values may contain **binary data**.

The script:
- Attempts UTF-8 decoding
- If decoding fails → **Base64 encodes the value**
- Stores a flag indicating Base64 encoding

This guarantees:
- No data corruption
- Backup file remains valid JSON

---

#### 6.4 Backup File Details

- Backup directory:  
- Backup format: JSON
- Default file name:

redis_backup_YYYYMMDD_HHMMSS.json


Each key entry includes:
- Redis type
- Value
- Base64 flags (key/value)

---


### 🔚 Summary 

`redis_cache_backup_and_deletion.py` is a high-impact operational utility
used to back up and delete Redis cache data in a controlled manner.
By supporting all common Redis data types and binary-safe backups,
it provides a reliable safety net before destructive operations.
However, because it can permanently delete cache data and configuration files,
it must be executed deliberately, reviewed carefully, and monitored closely
whenever used in BOD/EOD or recovery workflows.
