## 1️⃣ Purpose and Business Intent

`nse_span_downloader.py` is a **risk-critical reference data ingestion script**
responsible for downloading **NSE SPAN margin files** and preparing them for
downstream margin calculation and risk-management processes.

SPAN (Standard Portfolio Analysis of Risk) files are used to:
- Calculate margin requirements
- Evaluate portfolio risk
- Enforce exchange-mandated risk controls

> 🔒 If this script fails or consumes incorrect data,  
> **margin calculations may be wrong**, leading to serious risk exposure.

---

### 2️⃣ Authoritative Data Source (From Where the Files Are Downloaded)

All SPAN files are downloaded **directly from NSE’s official archive**.

**Primary source domain:**
https://nsearchives.nseindia.com

css
Copy code

**SPAN directory:**
[https://nsearchives.nseindia.com/archives/nsccl/span/](https://nsearchives.nseindia.com/archives/nsccl/span/)



**Published by:**  
:contentReference[oaicite:0]{index=0}

---

#### 2.1 SPAN File Naming Convention

For a given trading date (`YYYYMMDD`), the script attempts to download files
in the following **priority order**:
```
nsccl.YYYYMMDD.i5.zip
nsccl.YYYYMMDD.i4.zip
nsccl.YYYYMMDD.i3.zip
nsccl.YYYYMMDD.i2.zip
nsccl.YYYYMMDD.i1.zip
nsccl.YYYYMMDD.s.zip
```


Meaning:
- `i1`–`i5` → Intraday SPAN snapshots
- `s` → Final settlement SPAN file

The script **stops at the first successfully downloaded file**.

---

### 3️⃣ Execution Context

The script is implemented as a **standalone CLI utility** and is executed:

- Automatically as part of the BOD / pre-risk setup
- Manually by operations teams when SPAN publication is delayed

The script performs:
- External HTTP downloads
- ZIP validation and extraction
- File renaming and normalization

It does **not**:
- Write to the database
- Write to Redis
- Perform margin calculations itself

---

### 4️⃣ Input Contract (CLI Arguments)

| Argument | Required | Description |
|------|--------|-------------|
| `--date` | ❌ | Trading date in `YYYYMMDD` format (defaults to current date) |
| `--output-dir` | ❌ | Local directory to store SPAN files (default: `downloads/`) |

If no date is provided, the script assumes **current system date**.

### 5️⃣ Genuine Runtime Dependencies (Critical & Enforced)

This script is **heavily dependent on external systems**.

---

#### 5.1 NSE Archive Availability (Primary Dependency)

- NSE archive must be reachable
- SPAN files must be published for the given date
- File naming conventions must remain unchanged

If NSE:
- delays publication
- skips intraday snapshots
- changes filenames  

the script **cannot recover automatically**.

---

#### 5.2 NSE Publication Timing Dependency

SPAN files are **time-sensitive**.

Operational realities:
- Intraday files (`i*`) may not exist on holidays
- Settlement file (`s`) may be delayed
- Early execution can result in HTTP 404

Correct scheduling is **mandatory**.

---

#### 5.3 File System Dependencies

Local requirements:
- Write permission in output directory
- Sufficient disk space
- Ability to extract ZIP archives

Failure in any step results in script termination.

---

#### 5.4 ZIP Structure Dependency

The script assumes:
- ZIP contains at least one file
- The first file is the SPAN data file

Any structural change in ZIP content may break extraction logic.

---


### 🔚 Summary (Manager / Risk View)

`nse_span_downloader.py` ingests official NSE-published SPAN margin files
and prepares them for downstream risk and margin systems.
Its execution is highly sensitive to NSE publication timing, archive availability,
and network stability.  
Because SPAN data directly affects margin computation, this script is
**risk-critical** and must be scheduled, monitored, and validated carefully
during every BOD cycle.

---

