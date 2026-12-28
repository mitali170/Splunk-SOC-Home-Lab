### Windows Failed Logon Detection

- **Event ID:** 4625
- **Log Source:** Windows Security Event Log
- **Index:** soc_lab
- **Sourcetype:** WinEventLog:Security
- **Purpose:** Identify individual failed Windows authentication attempts.
- **Testing:** Successfully verified using a controlled failed-logon event.

### Windows Brute-Force Detection

- **Event ID:** 4625
- **Log Source:** Windows Security Event Log
- **Index:** soc_lab
- **Sourcetype:** WinEventLog:Security
- **Threshold:** 5 failed attempts within a 5-minute fixed bucket.
- **Grouping:** Host and attempted username.
- **Purpose:** Identify repeated failed authentication attempts.
- **Testing:** SPL validated; threshold alert not yet triggered.