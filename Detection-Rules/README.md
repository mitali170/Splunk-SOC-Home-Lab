### 22. Windows Special Privileges Assigned

- **Source:** Windows Security Event Log
- **Event ID:** 4672
- **Purpose:** Monitors logon sessions receiving special privileges.
- **Fields:** Timestamp, host, account, domain, privilege information and event message.
- **Status:** Successfully validated with 488 matching events.
- **SPL File:** `windows-privileged-logon.spl`
- **Security relevance:** Helps investigate unexpected privileged logons and potential privilege misuse.
- **Note:** SYSTEM and legitimate administrative accounts commonly generate this event.