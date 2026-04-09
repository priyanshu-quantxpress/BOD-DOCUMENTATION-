## 📄 Script Deep Dive: download_contract_master.py

---

### 1️⃣ Purpose and Business Intent

`download_contract_master.py` is a **core reference-data ingestion script**
responsible for downloading the **NSE Contract Master files** required for
instrument definition, validation, and downstream market-data processing.

Its primary responsibilities are:
- Authenticate with NSE’s secure extranet API
- Download **compressed contract master files**
- Decompress and normalize them into usable text files
- Store raw compressed data in Redis for fast access and audit

This script is **foundational** for any system that relies on:
- Instrument master data
- Contract definitions
- Symbol–token–expiry mappings

> 🔒 If this script fails, **instrument-related processing must not proceed**.

---

### 2️⃣ Authoritative Data Source (From Where the Files Are Downloaded)

This script downloads data from **NSE’s official secure extranet APIs**.

**Provided by:**  
:contentReference[oaicite:1]{index=1}

---

#### 2.1 Base API Endpoints
Base URL : [https://www.connect2nse.com/extranet-api](https://www.connect2nse.com/extranet-api)

```Login API : /login/2.0
File Download API : /common/file/download/2.0


```


These endpoints are **authenticated**, **member-restricted**, and **not public**.

---

#### 2.2 Files Downloaded

The script downloads the following **compressed reference files**:

| File Name | Segment | Folder Path | Description |
|---------|--------|------------|-------------|
| `security.gz` | CM | `/ntneat` | Security master data |
| `contract.gz` | CM | `/ntneat` | Contract master data |

Both files are published and maintained by NSE and represent the
**authoritative contract definitions**.

---

### 3️⃣ Authentication Model (Critical Dependency)

Before any download, the script performs an **authenticated login**.

**Login API:**
POST [https://www.connect2nse.com/extranet-api/login/2.0](https://www.connect2nse.com/extranet-api/login/2.0)
**Required credentials:**
- `memberCode`
- `loginId`
- `encryptedPassword`

On successful login:
- NSE returns a **Bearer token**
- The token is stored in memory and used for all download requests

If authentication fails:
- No file download is attempted
- Script exits immediately

### 4️⃣ Execution Context

The script is implemented as a **standalone CLI utility** and is executed:

- Automatically via `process_master.py` during BOD
- Manually for validation, re-runs, or recovery

The script performs:
- Secure network calls
- File system writes
- GZIP decompression
- Redis writes

Because of this, it is considered a **high-impact infrastructure script**.

### 4️⃣ Dependencies (Critical, Genuine & Enforced)

`download_nse_most_active_scripts.py` is a **network- and cache-dependent script**.
It has no database dependency, but it is **highly sensitive to external services**.
Any failure in these dependencies directly impacts real-time data availability.

---

#### 4.1 NSE Public API Dependency (Primary Dependency)

The script depends entirely on the availability of the NSE public API endpoint:

[https://www.nseindia.com/api/live-analysis-variations](https://www.nseindia.com/api/live-analysis-variations)

Provided by:  
:contentReference[oaicite:0]{index=0}

This dependency has multiple implicit constraints:

- NSE must allow access from the host IP
- The API must be publicly reachable (no maintenance / outage)
- The API must return data in CSV format
- The API response structure must remain stable

If NSE:
- blocks the IP  
- changes the API path  
- removes CSV support  

then the script **cannot function**, regardless of internal correctness.


## 1.4 First Step: Writing a New File-Parsing Script

If you want to parse a **new file** as part of BOD, follow these steps.

---

### Step 1: Identify the File Clearly

Before writing any code, identify:
- File name pattern
- Fixed daily location
- Purpose of the file
- Whether other processes depend on it

This helps decide **where it fits in the BOD order**.

---

### Step 2: Create a New Script Inside `utils/`

All new file-parsing scripts must be added inside the `utils/` folder.

Example naming rules:
- Name should clearly describe the file
- One script should handle **one file type only**


![utils](https://raw.githubusercontent.com/priyanshu-quantxpress/MD-files/main/images/utils.png)


> New script added inside utils folder



### Step 3: What the Script Is Expected to Do

Every script inside `utils/` must follow these responsibilities:

1. Locate the file from its expected location  
2. Validate that the file exists  
3. Validate basic file correctness  
4. Process the file content  
5. Exit clearly with success or failure  

⚠️ Important rules:
- Script must be runnable on its own
- Script must not assume other scripts have already run unless explicitly ordered
- Script must fail clearly if the file is missing or invalid


### 6️⃣ Input Contract (CLI Arguments)

| Argument | Required | Description |
|------|--------|-------------|
| `--member_code` | ✅ | NSE member code |
| `--login_id` | ✅ | NSE login ID |
| `--encrypted_password` | ✅ | Encrypted NSE password |
| `--download_folder` | ❌ | Output folder (default: `downloads`) |

Missing any required argument causes **immediate script termination**.

`download_contract_master.py` securely downloads and prepares the NSE contract
and security master files using authenticated extranet APIs.
It enforces strict authentication, retry, and decompression logic while also
caching raw compressed data in Redis for performance and audit purposes.
The script is a critical dependency for all instrument-driven BOD processes
and must execute successfully for a valid trading day setup.

---

