### 14. Windows Suspicious PowerShell Activity

- **Source:** Windows PowerShell Operational Log
- **Event ID:** 4104
- **Purpose:** Identifies potentially suspicious PowerShell script patterns.
- **Detection patterns:** EncodedCommand, FromBase64String, DownloadString, Invoke-WebRequest, Start-BitsTransfer, ExecutionPolicy Bypass, WindowStyle Hidden, and Invoke-Expression.
- **Status:** Successfully tested using three controlled test events.
- **SPL File:** `windows-suspicious-powershell-activity.spl`
- **Note:** Keyword matches are investigation leads, not proof of malicious activity.