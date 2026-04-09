 Script : ftp_downloader.py

---

### 1️⃣ Purpose and Business Intent

`ftp_downloader.py` is a **generic file-ingestion utility script** designed to
download a **single file from a remote FTP server** and store it at a specified
local location.

Its primary responsibility is to:
- Establish a secure session with an FTP server
- Authenticate using provided credentials
- Download a specified remote file in binary-safe mode
- Persist the file locally for downstream BOD/EOD processing

This script is intentionally **generic and reusable** and does not contain
any exchange-specific or business-specific logic.

---

### 2️⃣ Execution Context

The script is implemented as a **standalone command-line utility** and is executed:

- As part of BOD/EOD workflows where data is delivered via FTP
- Manually by operations teams for recovery or ad-hoc downloads

The script performs:
- Network I/O (FTP protocol)
- File system writes

It does **not**:
- Modify databases
- Use Redis
- Depend on other BOD scripts

---

### 3️⃣  Runtime Dependencies (Critical Focus)

This script is **entirely dependency-driven**.
Its success depends more on **external infrastructure** than on internal logic.

---

#### 3.1 FTP Server Dependency (Primary Dependency)

The script depends on the availability and behavior of an **external FTP server**.

Required conditions:
- FTP server must be reachable on the network
- FTP service must be running
- FTP server must support standard `RETR` command
- Remote file path must exist exactly as provided

If the FTP server:
- is down
- rejects connections
- changes directory structure
- removes the file

the script **cannot recover or retry automatically**.

---

#### 3.2 FTP Authentication Dependency

The script uses **username + password authentication**.

Hard requirements:
- Credentials must be valid
- User must have permission to:
  - access the remote directory
  - retrieve the specified file

If authentication fails:
- FTP login is rejected
- Script exits without downloading the file

No anonymous or key-based authentication is supported.

---


#### 3.3 File System Dependencies

Local file system requirements:
- Write permission on the target directory
- Ability to create directories recursively
- Sufficient disk space for the downloaded file

Behavior enforced by code:
- Parent directory is auto-created if missing
- Script exits immediately if directory creation fails

If disk space is exhausted or permissions are missing:
- File write fails
- Download is aborted

---
### 4️⃣ Input Contract (CLI Arguments)

The script enforces **explicit input parameters**.

| Argument | Required | Description |
|------|--------|-------------|
| `--host` | ✅ | FTP server hostname or IP |
| `--user` | ✅ | FTP username |
| `--password` | ✅ | FTP password |
| `--remote-file` | ✅ | Absolute path of remote file |
| `--local-file` | ✅ | Absolute path for local save |

Missing any argument results in **immediate termination**.


### 5️⃣ Edge Cases and Failure Scenarios

#### 5.1 Remote File Does Not Exist
- FTP server returns error
- Script logs FTP error
- No local file is created

---

#### 5.2 Partial Download / Connection Drop
- FTP session terminates mid-transfer
- Local file may be incomplete
- No checksum or validation is performed

Operational cleanup may be required.

---



#### 5.3 Incorrect Local Path
- Directory creation fails
- Script exits immediately using `sys.exit(1)`

---

#### 5.4 Invalid Credentials
- Login fails
- Script exits before file transfer begins

---
### 🔚 Summary 

`ftp_downloader.py` is a lightweight file-ingestion utility whose successful
execution is **highly dependent on external systems rather than internal logic**.
Its reliability is primarily governed by:

- Availability and responsiveness of the remote FTP server  
- Validity and permissions of the provided FTP credentials  
- Stability of the underlying network connection  
- Write access and available space on the local file system  

The script intentionally avoids advanced mechanisms such as retries, resume
support, or file validation in order to keep its behavior **simple, predictable,
and transparent**.

Because of this design choice, the script requires **active operational monitoring**
when used in automated BOD/EOD workflows to ensure that external dependencies
are healthy and that any failures are detected and addressed promptly.
