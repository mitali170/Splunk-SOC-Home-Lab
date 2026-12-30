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

### 27. Linux Authentication Brute Force

- **Source:** Synthetic Linux authentication log
- **Sourcetype:** `soc:auth_demo`
- **Purpose:** Detects three or more failed authentication attempts grouped by source IP and username.
- **Fields:** Source IP, username and failed attempt count.
- **Status:** Previously validated with controlled synthetic authentication events.
- **SPL File:** `brute-force.spl`
- **Security relevance:** Demonstrates basic brute-force detection logic.

### 28. Linux SSH Brute Force

- **Source:** Linux SSH authentication logs
- **Sourcetype:** `linux:ssh:auth`
- **Purpose:** Detects five or more failed SSH password attempts from the same source IP against the same target account within a five-minute bucket.
- **Fields:** Timestamp, host, source IP, target username and failed attempt count.
- **Status:** Updated SPL successfully executed in Splunk; matching-event validation should be assessed separately.
- **SPL File:** `linux-ssh-brute-force.spl`
- **Security relevance:** Helps investigate repeated SSH authentication failures.
- **Note:** Uses fixed five-minute buckets, not a rolling window. The current extraction pattern supports IPv4 addresses.

### 29. Windows Account Lockout

- **Source:** Windows Security Event Log
- **Event ID:** 4740
- **Purpose:** Monitors user account lockout events.
- **Fields:** Timestamp, host, account name, domain and event message.
- **Status:** Query prepared; no matching event confirmed during lab testing.
- **SPL File:** `windows-account-lockout.spl`
- **Security relevance:** Helps investigate repeated authentication failures and potential account abuse.

### 30. Windows Audit Policy Change

- **Source:** Windows Security Event Log
- **Event ID:** 4719
- **Purpose:** Monitors changes to the system audit policy.
- **Fields:** Timestamp, host, account, domain and event message.
- **Status:** Query prepared; matching-event validation not confirmed.
- **SPL File:** `windows-audit-policy-change.spl`
- **Security relevance:** Helps investigate unexpected changes to security auditing configuration.

### 31. Windows Brute Force Detection

- **Source:** Windows Security Event Log
- **Event ID:** 4625
- **Purpose:** Detects five or more failed logon events for an account on a host within a five-minute bucket.
- **Fields:** Timestamp, host, attempted account, workstation, source IP and failed attempt count.
- **Status:** Query prepared; threshold-trigger validation not confirmed.
- **SPL File:** `windows-brute-force.spl`
- **Security relevance:** Helps investigate repeated Windows authentication failures.
- **Note:** Uses fixed five-minute buckets.

### 32. Windows Failed Logon Investigation

- **Source:** Windows Security Event Log
- **Event ID:** 4625
- **Purpose:** Displays failed Windows logon activity for investigation.
- **Fields:** Timestamp, host, attempted account, workstation, source IP, logon type and failure reason.
- **Status:** Previously validated with controlled failed-logon events.
- **SPL File:** `windows-failed-logon.spl`
- **Security relevance:** Provides context for investigating unsuccessful authentication attempts.

### 33. Windows Local Group Membership Change

- **Source:** Windows Security Event Log
- **Event ID:** 4732
- **Purpose:** Monitors additions to security-enabled local groups and extracts member and group security identifiers.
- **Fields:** Timestamp, host, member SID, group SID, group name and event message.
- **Status:** Previously validated with a controlled lab group membership change.
- **SPL File:** `windows-group-membership-change.spl`
- **Security relevance:** Helps investigate unexpected additions to privileged or sensitive local groups.

### 34. Windows PowerShell Script Block Logging

- **Source:** Windows PowerShell Operational Logs
- **Event ID:** 4104
- **Purpose:** Displays PowerShell script block execution telemetry.
- **Fields:** Timestamp, host, event ID, message and script block text.
- **Status:** Validated; PowerShell Event ID 4104 telemetry is being ingested.
- **SPL File:** `windows-powershell-script-block.spl`
- **Security relevance:** Provides visibility into PowerShell scripts for security investigations.

### 35. Windows Process Creation Monitoring

- **Source:** Windows Security Event Log
- **Event ID:** 4688
- **Purpose:** Monitors process creation activity.
- **Fields:** Timestamp, host, process name, parent process, command line and event message.
- **Status:** Validated; Event ID 4688 telemetry is being ingested.
- **SPL File:** `windows-process-creation.spl`
- **Security relevance:** Helps investigate unusual process execution and parent-child process relationships.

### 36. Windows Security Group Membership Changes

- **Source:** Windows Security Event Log
- **Event IDs:** 4728, 4732, 4756
- **Purpose:** Monitors additions to global, local and universal security groups.
- **Fields:** Timestamp, host, event ID, activity type, account, domain and event message.
- **Status:** Query prepared; individual event coverage should be validated.
- **SPL File:** `windows-security-group-membership-change.spl`
- **Security relevance:** Helps investigate unexpected security group membership changes.

### 37. Windows Security Log Cleared

- **Source:** Windows Security Event Log
- **Event ID:** 1102
- **Purpose:** Monitors events indicating that the Windows Security audit log was cleared.
- **Fields:** Timestamp, host, account, domain and event message.
- **Status:** Query prepared; no matching event confirmed. The Security log was not deliberately cleared for testing.
- **SPL File:** `windows-security-log-cleared.spl`
- **Security relevance:** Helps investigate possible attempts to remove security audit evidence.

### 38. Windows Suspicious Process Execution

- **Source:** Windows Security Event Log
- **Event ID:** 4688
- **Purpose:** Monitors execution of selected command interpreters and utilities, including PowerShell, CMD, WScript, CScript, MSHTA, Rundll32 and Regsvr32.
- **Fields:** Host, process name, parent process, command line and execution count.
- **Status:** Query prepared; process execution telemetry is available.
- **SPL File:** `windows-suspicious-process-execution.spl`
- **Security relevance:** Helps investigate potentially unusual process execution.
- **Note:** These processes also have legitimate administrative uses.

### 39. Windows User Account Creation

- **Source:** Windows Security Event Log
- **Event ID:** 4720
- **Purpose:** Monitors creation of Windows user accounts.
- **Fields:** Timestamp, host, event ID and event message.
- **Status:** Previously validated with a controlled temporary lab account.
- **SPL File:** `windows-user-account-creation.spl`
- **Security relevance:** Helps investigate unexpected account creation.

### 40. Windows User Account Deletion

- **Source:** Windows Security Event Log
- **Event ID:** 4726
- **Purpose:** Monitors deletion of Windows user accounts.
- **Fields:** Timestamp, host, event ID and event message.
- **Status:** Previously validated with controlled lab account activity.
- **SPL File:** `windows-user-account-deletion.spl`
- **Security relevance:** Helps investigate unexpected account deletion.

### 41. Windows User Account Lifecycle

- **Source:** Windows Security Event Log
- **Event IDs:** 4720, 4722, 4725, 4726
- **Purpose:** Monitors account creation, enabling, disabling and deletion.
- **Fields:** Timestamp, host, event ID, account activity, account name, domain and event message.
- **Status:** Query prepared; individual lifecycle event coverage should be validated.
- **SPL File:** `windows-user-account-lifecycle.spl`
- **Security relevance:** Provides visibility into changes to Windows user account states.
