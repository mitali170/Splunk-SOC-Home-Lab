### 15. Windows PowerShell Download Activity

- **Source:** Windows PowerShell Operational Log
- **Event ID:** 4104
- **Purpose:** Identifies PowerShell script blocks containing common download-related commands and URL patterns.
- **Detection patterns:** DownloadString, DownloadFile, Invoke-WebRequest, Invoke-RestMethod, Start-BitsTransfer, WebClient, HTTP and HTTPS URLs.
- **Status:** Tested successfully; one controlled Invoke-WebRequest keyword event matched.
- **SPL File:** `windows-powershell-download-activity.spl`
- **Note:** A matching keyword does not prove that a download occurred or that the activity was malicious.