### \### Windows Security Audit Log Cleared Detection

### 

### \- \*\*Event ID:\*\* 1102

### \- \*\*Log Source:\*\* Windows Security Event Log

### \- \*\*Index:\*\* soc\_lab

### \- \*\*Sourcetype:\*\* WinEventLog:Security

### \- \*\*Purpose:\*\* Detect clearing of the Windows Security audit log.

### \- \*\*Detection Logic:\*\* Identifies Event ID 1102 and preserves raw event details.

### \- \*\*Security Relevance:\*\* Helps investigate attempts to remove security audit evidence.

### \- \*\*Testing:\*\* SPL query validated; no Event ID 1102 observed in the lab.

### \- \*\*Status:\*\* Monitoring rule prepared; event not yet triggered.

