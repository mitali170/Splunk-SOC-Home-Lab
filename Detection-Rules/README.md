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

### 25. Windows Suspicious Command-Line Activity

- **Source:** Windows Security Event Log
- **Event ID:** 4688
- **Purpose:** Identifies suspicious command-line indicators, including encoded PowerShell commands, execution-policy bypass, hidden windows, shadow copy deletion and event log clearing.
- **Fields:** Timestamp, host, process name, parent process, detection reason and command line.
- **Status:** Successfully validated with 23 matching events.
- **SPL File:** `windows-suspicious-command-line.spl`
- **Security relevance:** Helps investigate suspicious process execution and potentially malicious command-line activity.
- **Note:** Keyword matches are investigation indicators and do not independently confirm malicious activity.

### 26. Windows Suspicious PowerShell Activity

- **Source:** Windows PowerShell Operational Logs
- **Event ID:** 4104
- **Purpose:** Identifies potentially suspicious PowerShell script patterns involving dynamic expression execution, assembly loading, Defender configuration changes and AMSI-related indicators.
- **Fields:** Timestamp, host, event ID, detection reason and script content.
- **Status:** Query successfully executed; zero matching events in the current dataset.
- **SPL File:** `windows-suspicious-powershell-activity.spl`
- **Security relevance:** Helps investigate potentially suspicious PowerShell execution and security-control modifications.
- **Note:** Indicators are keyword-based and do not independently establish malicious activity.
