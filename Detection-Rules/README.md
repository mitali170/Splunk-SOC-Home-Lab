### \### Windows User Account Creation Detection

### 

### \- \*\*Event ID:\*\* 4720

### \- \*\*Log Source:\*\* Windows Security Event Log

### \- \*\*Index:\*\* soc\_lab

### \- \*\*Sourcetype:\*\* WinEventLog:Security

### \- \*\*Purpose:\*\* Detect newly created Windows user accounts.

### \- \*\*Detection Logic:\*\* Identifies account creation events and preserves raw event details.

### \- \*\*Security Relevance:\*\* Helps investigate unauthorized account creation and potential persistence.

### \- \*\*Testing:\*\* Successfully verified using a controlled local test account.

### \- \*\*Status:\*\* Event ingestion and SPL query validated.

