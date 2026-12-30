### 19. Windows Audit Policy Changes

- **Source:** Windows Security Event Log
- **Event ID:** 4719
- **Purpose:** Detects changes to Windows system audit policy.
- **Fields:** Timestamp, host, account, domain and event message.
- **Status:** Successfully validated with one actual event.
- **SPL File:** `windows-audit-policy-change.spl`
- **Security relevance:** Unauthorized audit policy changes may reduce security monitoring and visibility.