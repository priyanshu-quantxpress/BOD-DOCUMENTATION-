# 📄 `download_and_process_bhavcopy.py`

---

## 1️⃣ Script Overview

This script is a **market data ETL pipeline**.

Its responsibilities:

```
DOWNLOAD → EXTRACT →NORMALIZE → ROUTE → UPSERT → STORE
```

It processes:

- Cash Market (CM) Bhavcopy
- Futures & Options (FO) Bhavcopy
- Index OHLC data

and loads them into structured historical tables.

---

### GLOBAL CONSTANTS

---

### `PROCESS_PATH`

```python
PROCESS_PATH = os.path.abspath(os.path.join(os.path.dirname(__file__),'..'))
```

### Purpose

Defines root project folder.

### Why needed

Allows relative imports and predictable paths.

---

### `DOWNLOAD_FOLDER`

Defines where downloaded files are stored.

### Role

Acts as staging area before processing.

---

### Database Constants

```python
DATABASE_NAME
DATABASE_URL
FULL_DB_URL
```

### Purpose

Centralizes DB connection configuration.

---

### `download_bhavcopy_file()`

---

### 📌 Signature

```python
download_bhavcopy_file(url, destination_folder=".", unzip_if_zip=True)
```

---

## 🎯 Purpose

Downloads Bhavcopy files from exchange servers.

---

### Step-by-step Internal Flow

### 1️⃣ Ensure directory exists

```python
os.makedirs(destination_folder, exist_ok=True)
```

Prevents failure when download path missing.

---

### 2️⃣ Extract filename from URL

```python
file_name = url.split("/")[-1]
```

Used for local storage.

---

### 3️⃣ Create HTTP session

```python
headers = {"User-Agent":"...","Referer":"https://www.nseindia.com/"
}
```

### Why critical

NSE blocks requests without browser-like headers.

---

### 4️⃣ Stream download

```python
r.iter_content(8192)
```

Benefits:

- Low memory usage
- Handles large files safely

---

### 5️⃣ ZIP handling

```python
zipfile.is_zipfile(file_path)
```

If ZIP:

```
extract → remove archive
```

---

## Output

Returns:

```
extractedfile path
```

or

```
None if failed
```

---

## Side Effects

- Writes files to disk
- Deletes ZIP after extraction

---

## Failure Scenarios

- HTTP 403 (anti-bot)
- network timeout
- corrupt zip

---

### `create_database()`

---

## Purpose

Guarantees target DB exists.

---

## Logic

```python
CREATE DATABASE IF NOT EXISTS
```

---

## Why Important

Makes script self-initializing.

No manual DB setup required.

---

## Side Effects

Creates DB if missing.

---

### `create_tables()`


## Purpose

Creates schema required for historical storage.

---

## Base Columns

Includes:

- OHLC fields
- volume
- open interest
- settlement prices

---

## Tables Created

| Table | Data Type |
| --- | --- |
| futures_daily | Futures |
| options_daily | Options |
| equity_daily | Equity + index |

---

## Important Design Choice

Primary Key:

```
InstrumentName+Timestamp
```

This enables deterministic UPSERT.

---

### `detect_files()`



## Purpose

Auto-detects downloaded FO and CM files.

---

## Logic

Scans download directory:

```python
if"BHAVCOPY_NSE_FO"in filename
```

---

## Output

```python
(fo_file_path, cm_file_path)
```

---

## Why Needed

Filenames include dates; cannot hardcode.

---

### `process_file(fp)`



## Purpose

Entry point for CSV parsing.


## Steps

1️⃣ Read CSV

2️⃣ Handle malformed single-column files

3️⃣ Pass DataFrame → normalization layer

---

## Error Strategy

On failure:

```
Returnempty DataFrame
```

(prevents crash)

---

### `normalize_df(df)`

---

## ⭐ MOST IMPORTANT FUNCTION

This converts raw exchange data → internal standard.


## Step 1 — Column Renaming

Exchange columns:

```
OpnPric →OpenTtlTradgVol →Volume
```

---

## Why

Exchange formats may change slightly across files.


## Step 2 — Column Filtering

Keeps only required internal fields.

---

## Step 3 — Type Conversion

```python
pd.to_numeric(errors="coerce")
```

Ensures DB-safe data.

---

## Step 4 — Timestamp Conversion

Creates uniform datetime format.

---

## Step 5 — Instrument Name Reconstruction

Function:

```python
fix_name(row)
```

---

### Logic

### Options (STO)

```
SYMBOL + EXPIRY + STRIKE + CE/PE
```

### Futures (STF)

```
SYMBOL + EXPIRY + FUT
```

### Equity (STK)

```
SYMBOL
```

---

### Why Critical

Different exchange naming rules become unified.

Downstream systems depend on this exact format.

---

## Step 6 — Parallel Processing

```python
ThreadPoolExecutor()
```

Used for faster symbol transformation.

---

## Output

Clean standardized DataFrame.

---

### `get_table_name(tp)`

---

## Purpose

Routes instrument types to tables.

---

## Mapping

| Type | Target |
| --- | --- |
| STK | Equity |
| STO | Options |
| STF | Futures |

---

### `insert_df_by_type(df, engine)`

---

## Purpose

Row-level dynamic routing + UPSERT.

---

## Step-by-step

### 1️⃣ Iterate rows

Each row classified individually.

---

### 2️⃣ Determine table

```python
get_table_name(FinInstrmTp)
```

---

### 3️⃣ Load metadata dynamically

```python
Table(... autoload_with=engine)
```

---

### 4️⃣ Build insert statement

```python
mysql_insert(table)
```

---

### 5️⃣ UPSERT Logic

```python
on_duplicate_key_update()
```

---

## Why This Matters

- Safe re-runs
- Late corrections overwrite old data
- No duplicate records

---

### `fetch_and_store_index_ohlc()`

---

## Purpose

Fetches index OHLC not available in Bhavcopy.

---

## Steps

1️⃣ POST request to API

2️⃣ Retry mechanism

3️⃣ Parse JSON payload

4️⃣ Insert into equity table

---

## Retry Strategy

```python
Retry(total=3)
```

Prevents failure due to temporary downtime.

---

## Output

Writes index OHLC rows into DB.

---

### `parse_args()`

---

CLI parser.

Allows overriding:

- download directory
- DB URL
- database name

---

### `main()`

---

## Master Orchestration Flow

```
Fetchindex data
↓
Download FO & CM files
↓Create DB +tables
↓
Detect files
↓
Normalize data
↓Insertby instrumenttype
↓Log final counts
```

---

## Why Important

This function defines full ETL pipeline lifecycle.

---

## — `download_and_process_bhavcopy.py`

---

### 1️⃣ Script Overview

This script is a **market data ETL pipeline**.

Its responsibilities:

```
DOWNLOAD → EXTRACT →NORMALIZE → ROUTE → UPSERT → STORE
```

It processes:

- Cash Market (CM) Bhavcopy
- Futures & Options (FO) Bhavcopy
- Index OHLC data

and loads them into structured historical tables.

---

### GLOBAL CONSTANTS

---

### `PROCESS_PATH`

```python
PROCESS_PATH = os.path.abspath(os.path.join(os.path.dirname(__file__),'..'))
```

### Purpose

Defines root project folder.

### Why needed

Allows relative imports and predictable paths.

---

### `DOWNLOAD_FOLDER`

Defines where downloaded files are stored.

### Role

Acts as staging area before processing.

---

### Database Constants

```python
DATABASE_NAME
DATABASE_URL
FULL_DB_URL
```

### Purpose

Centralizes DB connection configuration.

---

### `download_bhavcopy_file()`

---

### Signature

```python
download_bhavcopy_file(url, destination_folder=".", unzip_if_zip=True)
```

---

### Purpose

Downloads Bhavcopy files from exchange servers.

---

### Step-by-step Internal Flow

### 1️⃣ Ensure directory exists

```python
os.makedirs(destination_folder, exist_ok=True)
```

Prevents failure when download path missing.

---

### 2️⃣ Extract filename from URL

```python
file_name = url.split("/")[-1]
```

Used for local storage.

---

### 3️⃣ Create HTTP session

```python
headers = {"User-Agent":"...","Referer":"https://www.nseindia.com/"
}
```

### Why critical

NSE blocks requests without browser-like headers.

---

### 4️⃣ Stream download

```python
r.iter_content(8192)
```

Benefits:

- Low memory usage
- Handles large files safely

---

### 5️⃣ ZIP handling

```python
zipfile.is_zipfile(file_path)
```

If ZIP:

```
extract → remove archive
```

---

### Output

Returns:

```
extractedfile path
```

or

```
None if failed
```

---

### Side Effects

- Writes files to disk
- Deletes ZIP after extraction

---

### Failure Scenarios

- HTTP 403 (anti-bot)
- network timeout
- corrupt zip

---

## `create_database()`

---

## Purpose

Guarantees target DB exists.

---

### Logic

```python
CREATE DATABASE IF NOT EXISTS
```

---

### Why Important

Makes script self-initializing.

No manual DB setup required.

---

### Side Effects

Creates DB if missing.

---

### `create_tables()`

---

### Purpose
Creates schema required for historical storage.

---

### Base Columns

Includes:

- OHLC fields
- volume
- open interest
- settlement prices

---

### Tables Created

| Table | Data Type |
| --- | --- |
| futures_daily | Futures |
| options_daily | Options |
| equity_daily | Equity + index |

---

### Important Design Choice

Primary Key:

```
InstrumentName+Timestamp
```

This enables deterministic UPSERT.

---

### `detect_files()`

---

### Purpose

Auto-detects downloaded FO and CM files.

---

### Logic

Scans download directory:

```python
if"BHAVCOPY_NSE_FO"in filename
```

---

### Output

```python
(fo_file_path, cm_file_path)
```

---

### Why Needed

Filenames include dates; cannot hardcode.

---

###`process_file(fp)`

---

### Purpose

Entry point for CSV parsing.

---

### Steps

1️⃣ Read CSV

2️⃣ Handle malformed single-column files

3️⃣ Pass DataFrame → normalization layer

---

### Error Strategy

On failure:

```
Returnempty DataFrame
```

(prevents crash)

---

### FUNCTION 6 — `normalize_df(df)`

---

### MOST IMPORTANT FUNCTION

This converts raw exchange data → internal standard.

---

### Step 1 — Column Renaming

Exchange columns:

```
OpnPric →OpenTtlTradgVol →Volume
```

---

### Why

Exchange formats may change slightly across files.

---

### Step 2 — Column Filtering

Keeps only required internal fields.

---

### Step 3 — Type Conversion

```python
pd.to_numeric(errors="coerce")
```

Ensures DB-safe data.

---

### Step 4 — Timestamp Conversion

Creates uniform datetime format.

---

### Step 5 — Instrument Name Reconstruction

Function:

```python
fix_name(row)
```

---

### Logic

### Options (STO)

```
SYMBOL + EXPIRY + STRIKE + CE/PE
```

### Futures (STF)

```
SYMBOL + EXPIRY + FUT
```

### Equity (STK)

```
SYMBOL
```

---

### Why Critical

Different exchange naming rules become unified.

Downstream systems depend on this exact format.

---

### Step 6 — Parallel Processing

```python
ThreadPoolExecutor()
```

Used for faster symbol transformation.

---

### Output

Clean standardized DataFrame.

---

### `get_table_name(tp)`

---

### Purpose

Routes instrument types to tables.

---

### Mapping

| Type | Target |
| --- | --- |
| STK | Equity |
| STO | Options |
| STF | Futures |

---

### `insert_df_by_type(df, engine)`

---

### Purpose

Row-level dynamic routing + UPSERT.

---

### Step-by-step

### 1️⃣ Iterate rows

Each row classified individually.

---

### 2️⃣ Determine table

```python
get_table_name(FinInstrmTp)
```

---

### 3️⃣ Load metadata dynamically

```python
Table(... autoload_with=engine)
```

---

### 4️⃣ Build insert statement

```python
mysql_insert(table)
```

---

### 5️⃣ UPSERT Logic

```python
on_duplicate_key_update()
```

---

### Why This Matters

- Safe re-runs
- Late corrections overwrite old data
- No duplicate records

---

###  `fetch_and_store_index_ohlc()`

---

## Purpose

Fetches index OHLC not available in Bhavcopy.

---

### Steps

1️⃣ POST request to API

2️⃣ Retry mechanism

3️⃣ Parse JSON payload

4️⃣ Insert into equity table

---

### Retry Strategy

```python
Retry(total=3)
```

Prevents failure due to temporary downtime.

---

### Output

Writes index OHLC rows into DB.

---

### `parse_args()`

---

CLI parser.

Allows overriding:

- download directory
- DB URL
- database name

---

### `main()`

---

## Master Orchestration Flow

```
Fetchindex data
↓
Download FO & CM files
↓Create DB +tables
↓
Detect files
↓
Normalize data
↓Insertby instrumenttype
↓Log final counts
```

---

## Why Important

This function defines full ETL pipeline lifecycle.

---