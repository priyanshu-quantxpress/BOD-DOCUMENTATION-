## 📄 Script: download_banned_instruements.py
### 1️⃣ Purpose and Design Intent

`download_banned_instruements.py` is a **regulatory compliance and risk-control script**
executed as part of the BOD workflow.

Its primary responsibility is to:
- Download the **official NSE list of banned F&O instruments**
- Persist the data into the internal database
- Ensure the trading system is aware of instruments that must be blocked

This script directly supports **exchange compliance**, **risk management**, and
**order validation logic**.

> 🔒 If this script is skipped or fails, the system may allow trading
> in instruments that are officially banned by the exchange.

---
### 2️⃣ Data Source (From Where the File Is Downloaded)

The script downloads data **directly from an official NSE archive endpoint**.

#### 📥 Source URL
[https://nsearchives.nseindia.com/content/fo/fo_secban.csv](https://nsearchives.nseindia.com/content/fo/fo_secban.csv)
#### 📄 File Description
- File Name: `fo_secban.csv`
- Published by: **National Stock Exchange (NSE)**
- Update Frequency: Daily (post exchange updates)
- Content Type: CSV

#### 📌 File Contents
| Column | Description |
|-----|-------------|
| Index | Row index (not used in DB) |
| Symbol | Trading symbol banned by NSE |

This file represents the **authoritative list** of banned F&O instruments.

---

### 3️⃣ Execution Context

The script is implemented as a **standalone CLI utility** and is executed:

- Automatically via `process_master.py` during BOD
- Manually for validation or recovery

The script performs **both network I/O and database writes**, making it
**high-impact and non-optional** in the BOD flow.

---
### 4️⃣ Genuine Runtime Dependencies (Actual & Enforced)

This script has **hard, non-negotiable dependencies** that must be satisfied.

---

#### 4.1 External Network Dependencies

- Internet connectivity must be available
- NSE archive endpoint must be reachable:

[https://nsearchives.nseindia.com](https://nsearchives.nseindia.com)
- Host IP must not be blocked by NSE

The script depends on:
- A valid `User-Agent` header
- Direct HTTP GET access

If NSE blocks the request:
- HTTP 403 / 401 is returned
- Script fails immediately

---
#### 4.3 Database Dependencies (Hard Requirement)

The script performs **direct INSERT operations** into MySQL.

Required conditions:
- MySQL server must be running
- Database must be reachable
- Target database must exist
- Table `BannedInstruments` must exist
- DB user must have `INSERT` privilege

Expected table schema (minimum):
```sql
BannedInstruments(
Symbol VARCHAR(...),
Reason VARCHAR(...),
IsBanned BOOLEAN,
IsUserCreated BOOLEAN
)
If table or privileges are missing:

Script fails during insertion

No fallback logic exists
```


---

### 1️⃣ Purpose and Business Intent

`download_bse_contract_master.py` is a **reference data acquisition script**
used in the BOD workflow to download and prepare **BSE contract master files**
required for instrument mapping and downstream processing.

Its primary responsibility is to:
- Download **official contract reference files** from BSE
- Extract and normalize filenames into **fixed, predictable names**
- Ensure downstream scripts can consume BSE reference data
  without handling date-based filenames

This script does **not** parse or load data into the database.
It strictly prepares **clean, standardized input files**.

---

### 2️⃣ Authoritative Data Sources (From Where the Files Are Downloaded)

All data is downloaded **directly from official BSE-controlled endpoints**.

#### 📥 Source 1: SCRIP Master File

**URL:**
[https://www.bseindia.com/downloads/Help/file/scrip.zip](https://www.bseindia.com/downloads/Help/file/scrip.zip)


**Provided by:**  
:contentReference[oaicite:1]{index=1}

**Contents after extraction:**
- Folder: `SCRIP/`
- File pattern:
SCRIP_<ddMMyy>.TXT


This file contains **BSE instrument reference data**
(e.g. scrip codes, symbols, ISINs).

---

#### 📥 Source 2: EQD (Equity Details) File

**URL:**


[https://www.bseindia.com/downloads1/CO_BSE.zip](https://www.bseindia.com/downloads1/CO_BSE.zip)
**Contents after extraction:**
- File pattern:
EQD_CO<ddMMyy>.csv

yaml
Copy code

This file contains **BSE equity master information**
used for equity-level mapping.

---

### 3️⃣ Execution Context

The script is implemented as a **standalone CLI utility** and is executed:

- Automatically via `process_master.py` during BOD
- Manually for recovery, testing, or file regeneration

The script performs:
- External network downloads
- ZIP extraction
- File renaming and movement

It does **not**:
- Modify databases
- Touch Redis
- Depend on other BOD scripts

---

### 4️⃣ Date Resolution Logic (Important)

The script resolves filenames using:
current_date - 1 day

yaml
Copy code

Reason:
- BSE publishes contract files **with previous trading date**
- Running the script on the same day before file publication
  would result in missing files

⚠️ This introduces a **time dependency**:
- Script should be run **after BSE publishes files**
- Weekend / holiday execution may require manual verification

---

### 5️⃣ Failure Handling and Edge Cases

#### 5.1 BSE Endpoint Unavailable
- HTTP request fails
- Script exits with non-zero code
- No files prepared

---

#### 5.2 ZIP Downloaded but Not a Valid ZIP
- Script checks `zipfile.is_zipfile`
- If invalid, extraction is skipped
- Downstream file rename fails

---

#### 5.3 Date-Based File Not Found
- Expected dated file does not exist
- Rename step is skipped silently
- Output files (`SCRIP.TXT`, `EQD.csv`) are missing

This may break downstream consumers.

`download_bse_contract_master.py` prepares authoritative BSE contract reference files
by downloading them from official BSE endpoints, extracting them, and normalizing
their filenames for downstream consumption.  
Its behavior is highly dependent on BSE publication timing and file naming conventions,
and it plays a critical role in ensuring reliable BSE instrument reference data
for the entire BOD workflow.
