### 22. Windows Special Privileges Assigned

- **Source:** Windows Security Event Log
- **Event ID:** 4672
- **Purpose:** Monitors logon sessions receiving special privileges.
- **Fields:** Timestamp, host, account, domain, privilege information and event message.
- **Status:** Successfully validated with 488 matching events.
- **SPL File:** `windows-privileged-logon.spl`
- **Security relevance:** Helps investigate unexpected privileged logons and potential privilege misuse.
- **Note:** SYSTEM and legitimate administrative accounts commonly generate this event.
### 23. Linux Suspicious Process Execution

- **Source:** Linux Audit Logs
- **Event Type:** EXECVE
- **Processes Monitored:** curl and wget
- **Purpose:** Identifies curl and wget executions containing HTTP or HTTPS URLs.
- **Fields:** Timestamp, host, process name, command arguments and execution count.
- **Status:** Successfully validated using a controlled wget --spider test.
- **SPL File:** `linux-suspicious-process-execution.spl`
- **Security relevance:** Helps investigate potentially suspicious command-line network activity.
- **Note:** URL-based execution is an investigation signal, not proof of malicious activity.

### 24. Windows PowerShell Download Activity

- **Source:** Windows PowerShell Operational Logs
- **Event ID:** 4104
- **Processes Monitored:** PowerShell download-related commands
- **Purpose:** Identifies script blocks containing DownloadString, DownloadFile, Invoke-WebRequest, Invoke-RestMethod and Start-BitsTransfer.
- **Fields:** Timestamp, host, event ID, activity type and script content.
- **Status:** Successfully validated with one matching Event ID 4104.
- **SPL File:** `windows-powershell-download-activity.spl`
- **Security relevance:** Helps investigate potentially suspicious PowerShell download activity.
- **Note:** Keyword matches do not establish that a network request or download succeeded.
