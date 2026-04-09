# 📄 Script: upload_cash_margin_db.py

---

### 1️⃣ Purpose and Business Intent

`upload_cash_margin_db.py` is a **BOD data update script** responsible for
updating **CashMargin values** for RMS entities in the database based on an
external cash margin file.

Its primary objective is to:
- Parse a client-wise cash margin file (multiple formats supported)
- Normalize RMS entity codes
- Update the `CashMargin` column in the `RMSEntities` table

> 🔒 Incorrect execution can directly impact **risk limits and margin validation**.

---

### 2️⃣ Input Data (Source & Format)

The script accepts a **single input file** that may be in one of the following formats:

#### 2.1 Pipe-Separated (No Header)
CLIENTCODE|100000
CLIENTABC|250000

yaml
Copy code

#### 2.2 Header-Based (CSV)
Columns are auto-detected using keyword matching:
- Client column → contains `client`
- Cash margin column → contains `cash`

The script dynamically adapts based on the detected format.

---

### 3️⃣ Execution Context

- Implemented as a **standalone CLI utility**
- Typically executed during **BOD RMS setup**
- Performs **file parsing + database updates**
- Does not create or delete tables

---

### 4️⃣ Input Contract (CLI Arguments)

| Argument | Required | Description |
|--------|----------|-------------|
| `--input_file` | ✅ | Cash margin input file |
| `--db_host` | ✅ | Database host |
| `--db_port` | ✅ | Database port |
| `--db_user` | ✅ | Database user |
| `--db_password` | ✅ | Database password |
| `--db_name` | ✅ | Database name |

---

### 5️⃣ Dependencies
- MySQL database must be reachable
- User must have `UPDATE` permission on `RMSEntities`
- Input file must exist and be readable

### 🔚 Summary (Manager / Operations View)

`upload_cash_margin_db.py` ensures that client-level cash margins are accurately
reflected in the RMS database at the start of the trading day. Its correctness
is critical for risk checks, margin validation, and order acceptance.
Because it directly updates financial risk parameters, it must be executed
carefully and verified as part of BOD RMS health checks.

---