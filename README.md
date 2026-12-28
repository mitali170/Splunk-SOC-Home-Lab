### Windows Failed Logon Detection

- **Event ID:** 4625
- **Log Source:** Windows Security Event Log
- **Index:** soc_lab
- **Sourcetype:** WinEventLog:Security
- **Purpose:** Identify failed Windows authentication attempts.
- **Detection Logic:** Counts failed logon events by host.
- **Testing:** Verified using a controlled failed-logon event on Windows 11.