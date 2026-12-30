### 16. Windows Suspicious Process Command-Line Detection

- **Source:** Windows Security Event Log
- **Event ID:** 4688
- **Purpose:** Identifies potentially suspicious command-line arguments during process creation.
- **Detection patterns:** EncodedCommand, FromBase64String, ExecutionPolicy Bypass, WindowStyle Hidden, VSSAdmin deletion and Wevtutil clearing commands.
- **Status:** Successfully tested with 19 matching events.
- **SPL File:** `windows-suspicious-command-line.spl`
- **Note:** Investigate parent processes and command-line context. Legitimate administrative and security software can produce matches.