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
