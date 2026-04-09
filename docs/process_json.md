##  `process.json` (Process Registration File)

`process.json` is the **most important configuration file** for BOD.

**What it defines:**
- Which scripts are part of BOD
- Execution order
- Script locations
- Required parameters

If a script is **not present in `process.json`**, it will:
- Never run
- Never appear in the UI
- Never be part of BOD


The Process Master does **not contain hardcoded workflows**.

Instead, it dynamically reads this file at startup and builds the execution plan.

---

## 🎯 Why This File Is Critical

If a process is **not defined here**, then:

- ❌ It will never execute
- ❌ It will not appear in monitoring/UI
- ❌ It will not participate in BOD/EOD flow


### 🧱 High-Level Structure

The file contains five major sections:

```
process.json
│
├──GlobalConfiguration
│   ├── base_path
│   ├── email settings
│   ├── redis settings
│
├── BOD Scheduling + Processes
│
├── EOD Scheduling + Processes
│
└── Process Monitoring Definitions
```

---

### 1️⃣ Global Configuration Section

---

### 🔹 `base_path`

### Purpose

Defines the default directory where most executable scripts are located.

### Why It Exists

Avoids repeating long absolute paths across multiple processes.

### How It Works

Inside process definitions:

```json
"application_path":"${base_path}\\script.py"
```

Process Master replaces:

```
${base_path}
```

with the configured base path at runtime.

### Operational Benefit

- Centralized path control
- Easier deployment changes
- Cleaner configuration

---

### 🔹 Email Configuration

### Fields

- SMTP host
- SMTP port
- sender identity
- recipient list

### Purpose

Used for:

- Process failure alerts
- Monitoring alerts
- Critical system warnings (disk space, downtime)

### Security Note

Credentials should ideally be:

- Environment variables
- Secret manager
- Encrypted config

instead of plain JSON.

---

### 🔹 Redis Configuration

### Fields

- Redis host
- Redis port
- Redis DB index

### Purpose

Redis is used as:

- Runtime status store
- UI state source
- Monitoring data sink
- Pub/Sub messaging bus

### Used By

- Process execution updates
- Process monitoring
- Manual process trigger commands

---

### 2️⃣ Scheduling Configuration

---

## 🔹 `bod_schedule_time`

Defines the **daily trigger time** for the BOD pipeline.

Format:

```
HHMMSS
```

Example meaning:

```
080000 → 08:00:00
```

### Behavior

At this time:

```
run_global_scheduled_processes(bod_processes)
```

is triggered.

---

### 🔹 `eod_schedule_time`

Defines the daily EOD workflow trigger time.

Runs the EOD process list sequentially.

---

### 3️⃣ BOD Processes Section

---

### Structure Overview

```json
"bod_processes":[{ process definition},{ process definition}]
```

Each entry defines one executable unit.

---

### 🔹 Common Fields (Each Process)

---

### `no`

Defines execution order.

### Important

Processes are sorted numerically before execution.

```
1 → runsfirst2 → runssecond
```

---

### `title`

Human-readable name.

Used in:

- Logs
- Email alerts
- UI display
- Redis entries

---

### `type`

Indicates pipeline type.

Values:

- `"bod"`
- `"eod"`

Used for grouping and scheduling.

---

### `schedule_time`

Legacy field — currently informational.

Execution order is controlled by:

```
no +global schedule
```

---

### `application_path`

Defines the executable script.

Supports:

```
${base_path}
```

replacement.

---

### `running_type`

Currently:

```
sequential
```

Indicates execution dependency chain.

---

### `is_active`

Controls activation without deleting config.

```
true  → process runsfalse → ignored
```

---

### `parameter`

Command-line arguments passed to script.

Example transformation:

```json
{"host":"localhost","port":6379}
```

becomes:

```bash
python script.py --host localhost --port 6379
```

---

### 🧠 BOD Execution Model

```
BODSchedulerTrigger
        ↓Sortprocessesbyno
        ↓Runprocess1
        ↓Runprocess2
        ↓...
```

If ANY process fails:

```
Execution stops immediately
```

---

### 🧩 Functional Categories Inside BOD

From the current configuration, BOD contains:

### 1️⃣ Data Acquisition

- Market files
- Contract masters
- Exchange files

---

### 2️⃣ File Management

- Copying input files

---

### 3️⃣ Redis Configuration Initialization

- Adapter info loading
- Instrument registration

---

### 4️⃣ Live Snapshot Feed Preparation

- Real-time market lists

---

### 4️⃣ EOD Processes Section

---

## Purpose

EOD workflow focuses on:

- Data safety
- Cleanup
- Archival
- End-of-day ingestion

---

## Typical EOD Lifecycle

```
Database backup
↓Database cleanup
↓
Redis backup/cleanup
↓
Daily market data ingestion
```

---

## Why Order Matters

Example:

```
Backup MUST happen before cleanup
```

This ordering protects data integrity.

---

## Key Design Pattern

EOD scripts mostly fall into:

### Safety Layer

- Database backups
- Cache backups

### Cleanup Layer

- Old logs
- stale data

### Final Data Ingestion

- Daily exchange files

---

### 5️⃣ Process Monitor Section

---

## Purpose

Defines processes that must be continuously monitored.

### Monitoring Includes

- Process running status
- CPU usage
- Memory usage
- Disk IO
- Docker container health

---

## Common Fields

| Field | Purpose |
| --- | --- |
| title | UI and alert name |
| process | executable or container name |
| type | docker / exe |
| start_flag | auto-start permission |
| stop_flag | auto-stop permission |

---

## Monitoring Behavior

Every 5 seconds:

```
process_master → psutil/docker stats
          ↓
publish metrics → Redis
```

If process not running:

- Alert email sent once
- Alert flag set until recovery

---

## Design Insight

This section turns Process Master into:

```
Process Supervisor + Monitoring Agent
```

not just a scheduler.

---

### 6️⃣ Runtime Flow Using This File

---

### Startup Flow

```
Load process.json
↓Validateconfiguration
↓Connect Redis
↓
Register process metadata
↓
Schedule BOD/EOD
↓Start monitoring
```

---

### During Execution

```
Readparameters
↓BuildCLIcommand
↓Runsubprocess
↓UpdateRedisstatus
↓UIreflectsstate
```

---