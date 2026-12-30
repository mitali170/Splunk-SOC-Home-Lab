### 21. Windows User Account Lifecycle Monitoring

- **Source:** Windows Security Event Log
- **Event IDs:** 4720, 4722, 4725, 4726
- **Purpose:** Monitors Windows user account creation, enabling, disabling and deletion.
- **Fields:** Timestamp, host, event ID, activity, account and event message.
- **Status:** Successfully validated with three matching events.
- **SPL File:** `windows-user-account-lifecycle.spl`
- **Security relevance:** Helps identify unauthorized account creation, privilege changes and account removal.