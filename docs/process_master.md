### 1.2.3 `process_master.py` (Central Runner)

`process_master.py` is the **central controller** of the system.

**What it does:**
- Reads `process.json`
- Identifies which processes exist
- Decides execution order
- Executes scripts from the `utils` folder
- Updates execution status for the UI

⚠️ Important:
- You **never add logic directly** into `process_master.py`
- You only **register** new scripts so that `process_master.py` can execute them

🧱 Architectural Role in BOD System
```
   Processes.json
        ↓
   process_master.py
        ↓
--------------------------------
| Scheduler (APScheduler)      |
| Process Executor             |
| Redis Status Updates         |
| Monitoring Thread            |
| Email Alerts                 |
--------------------------------
        ↓
   Individual Utility Scripts

```
## 1️⃣ Utility Functions

---

### 🔹 `safe_split_emails()`

### 📌 Code

```python
defsafe_split_emails(s):ifnot s:return []return [email.strip()for emailinstr(s).split(',')if email.strip()]
```

### 🎯 Purpose

Safely converts comma-separated email strings into a clean list.

### 🧠 Internal Logic

- Handles `None` safely.
- Trims whitespace.
- Removes empty entries.

### Example

```python
safe_split_emails("a@test.com, b@test.com")# ["a@test.com", "b@test.com"]
```

---

### 🔹 `send_failure_email()`

### 📌 Code

```python
defsend_failure_email(process_title, process_no, process_type, error_details, config):
    smtp_server = config.get("SMTP_SERVER")
    recipients = safe_split_emails(config.get("RECIPIENT_EMAILS",""))

    msg_body = f"""
Process{process_title} failed.
Details:{error_details}
"""for recipientin recipients:with smtplib.SMTP(smtp_server, config.get("SMTP_PORT"))as server:
            server.starttls()
            server.login(config.get("SENDER_EMAIL"), config.get("SENDER_PASSWORD"))
            server.sendmail(...)
```

### 🎯 Purpose

Sends failure notification emails.

### Side Effects

- External network communication via SMTP.
- Logging alerts.

---

### 🔹 `_calculate_delay_seconds()`

### Code

```python
def_calculate_delay_seconds(wait_time, wait_type, label=""):if wait_type =="minutes":returnfloat(wait_time) *60if wait_type =="hours":returnfloat(wait_time) *3600returnfloat(wait_time)
```

### Purpose

Normalizes wait times before/after execution.

---

## 🔹 `_normalize_cron_time()`

### Code

```python
def_normalize_cron_time(hour, minute, second):
    minute_add, second =divmod(second,60)
    minute += minute_add
    minute_add, minute =divmod(minute,60)
    hour = (hour + minute_add) %24return hour, minute, second
```

### Purpose

Prevents invalid cron scheduling due to overflow.

---

## 2️⃣ Process Execution Engine

---

## 🔹 `run_process()`

### 📌 Code (Core)

```python
defrun_process(job_config, base_path_arg, config):
    app_path = job_config.get("application_path")
    app_path = app_path.replace("${base_path}", base_path_arg)

    command = [sys.executable, app_path]

    result = subprocess.run(
        command,
        stdout=subprocess.PIPE,
        stderr=subprocess.STDOUT,
        check=True
    )
```

### 🎯 Purpose

Executes a single configured process.

### Execution Steps

```
SetRedisstatus →initialized
↓Resolvescriptpath
↓BuildCLIarguments
↓Applybeforewait
↓Runsubprocess
↓Captureoutput
↓Applyafterwait
↓StorelogsinRedis
```

### Output

```python
(success:bool, error_message:str)
```

---

## 🔹 `run_global_scheduled_processes()`

### Code

```python
for jobin processes_list:
    success, error = run_process(...)ifnot success:
        send_failure_email(...)break
```

### Purpose

Runs entire BOD or EOD pipeline sequentially.

### Important Behavior

Stops execution immediately on failure.

---

# 3️⃣ Process Lifecycle Management

---

## 🔹 `start_process()`

### Purpose

Starts infrastructure processes.

### Supported Types

- EXE → tmux session
- Docker → docker start

---

## 🔹 `stop_process()`

Stops running processes safely.

---

## 🔹 `is_exe_running()`

Checks whether process is active using psutil.

---

## 🔹 `is_docker_running()`

Checks docker container status.

---

## 🔹 `is_tmux_session_running()`

Validates tmux session existence.

---

## 4️⃣ Monitoring Engine

---

## 🔹 `monitor_processes()`

### Core Code

```python
whileTrue:for procin psutil.process_iter():
        ...

    rc.rpush("PROCESSESMONITOR:KEY", json.dumps(entry))
    time.sleep(5)
```

### Purpose

Continuous runtime monitoring.

### Metrics

- CPU
- Memory
- Disk IO
- PID
- Process status

### Alert Behavior

Sends email once if process missing.

---

## 🔹 `init_process_monitor()`

Initializes Redis monitoring keys.

---

## 🔹 `start_process_monitor_thread()`

Launches monitoring thread.

---

## 🔹 `stop_process_monitor_thread()`

Attempts graceful monitor shutdown.

---

## 5️⃣ Misc Utilities

---

## 🔹 `check_free_space()`

Prevents startup if disk space below threshold.

---

## 🔹 `clean_download_directory()`

Archives downloaded files after EOD.

---

## 6️⃣ Redis Listener

---

## 🔹 `redis_listener()`

### Purpose

Remote control via Redis PubSub.

### Supported Commands

| MessageCode | Action |
| --- | --- |
| 500101 | Run process |
| 500102 | Stop job |

---

## 7️⃣ Manual Control Functions

---

## 🔹 `display_menu()`

Prints operator CLI menu.

---

## 🔹 `run_manual_process()`

Schedules immediate execution.

---

## 🔹 `start_all_processes()`

Starts monitored infrastructure.

---

## 🔹 `stop_all_processes()`

Stops infrastructure and monitoring.

---

## 8️⃣ Main Function — System Bootstrap

---

## 🔹 `main()`

### Startup Flow

```
Loadconfiguration
↓
Initialize Redis
↓
Disk validation
↓
Setup PubSub
↓Load processes
↓Start monitor (if inside schedulewindow)
↓
Schedule BOD/EOD cron jobs
↓Start scheduler
↓
Interactive CLIloop
```

### Responsibilities

- Entire runtime initialization.
- Scheduler setup.
- Process registration.
