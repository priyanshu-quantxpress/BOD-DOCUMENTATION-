## 📄 Script Deep Dive: upolad_holding_position_db.py

---

### 1️⃣ Purpose and Business Intent

`upolad_holding_position_db.py` is a **BOD holdings ingestion script**
responsible for loading **client holding positions** into the database
by merging holding data with the instrument master.

Its primary objective is to:
- Parse client holding files in multiple formats
- Enrich holdings with instrument metadata
- Insert or update holdings into the `Holdings` table

> 🔒 Incorrect holdings data directly impacts **portfolio view, PnL, and risk calculations**.

---

### 2️⃣ Input Data Sources

#### 2.1 Holding File
Supported formats:
- CSV
- Excel (`.xls`, `.xlsx`)
- Pipe-separated text (no header)

Detected fields:
- UserID
- ISIN
- Quantity
- Buy Average Price

---

#### 2.2 Instrument Master File

- CSV format
- Required columns:
  - `ISIN`
  - `Symbol`
  - `Ticker`

Used to enrich holdings with:
- InstrumentName
- Ticker

---

### 3️⃣ Execution Context

- Standalone CLI utility
- Executed during **BOD position setup**
- Performs **table creation + upsert**
- Safe to run repeatedly

---

### 4️⃣ Input Contract (CLI Arguments)

| Argument | Required | Description |
|--------|----------|-------------|
| `--holding_file` | ✅ | Client holding file |
| `--instrument_file` | ✅ | Instrument master CSV |
| `--db_host` | ✅ | Database host |
| `--db_port` | ✅ | Database port |
| `--db_user` | ✅ | Database user |
| `--db_password` | ✅ | Database password |
| `--db_name` | ✅ | Database name |

---

### 5️⃣ Execution Flow (Step-by-Step)

1. Validate input files
2. Load holding file (format auto-detected)
3. Normalize holding columns
4. Load instrument master
5. Merge holdings with instrument data using ISIN
6. Create `Holdings` table if missing
7. Perform `INSERT ... ON DUPLICATE KEY UPDATE`
8. Log total processed rows

---

### 6️⃣ Database Schema

```sql
Holdings (
  UserID VARCHAR(50),
  ISIN VARCHAR(20),
  InstrumentName VARCHAR(100),
  Ticker VARCHAR(50),
  Quantity DOUBLE,
  BuyAvgPrice DOUBLE,
  PRIMARY KEY (UserID, ISIN)
)
```

### 7️⃣ Genuine Runtime Dependencies

#### 7.1 File System Dependency

- The **holding file** must exist at the specified path and be readable  
- The **instrument master file** must exist and contain valid data  
- Both files must be accessible at runtime; missing or unreadable files
  will cause the script to terminate before any database operation is performed  

---

### 🔚 Summary (Manager / Operations View)

`upolad_holding_position_db.py` ensures that client holding positions are
accurately loaded and enriched at the start of the trading day.
By merging holdings with the instrument master and applying **idempotent upsert
logic**, the script provides a reliable and repeatable foundation for
portfolio valuation, PnL computation, and risk assessment.

Because holdings data directly influences downstream trading and risk systems,
the successful execution of this script is **mandatory** to establish a
consistent and correct BOD state.


---
