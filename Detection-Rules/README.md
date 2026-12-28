## Detection 3: Linux Suspicious Process Execution Monitoring

**Objective:** Monitor selected process executions that may be relevant during security investigations.

**Log Source:** `/var/log/audit/audit.log`

**Splunk Index:** `soc_lab`

**Sourcetype:** `linux:audit`

**Audit Rule Key:** `soc_process_exec`

**Monitored System Call:** `execve`

**Detection Logic:**
- Search Linux Audit events for selected process names.
- Extract process name, executable path and audit user.
- Identify executions of curl and wget.
- Summarize matching events by process and user.

**Test Scenario:**
- Executed `curl --version` and `wget --version` on the Ubuntu SOC lab VM.
- Audit user: `yatin`
- Observed process names: `curl`, `wget`
- Observed executable paths: `/usr/bin/curl`, `/usr/bin/wget`

**Result:** Successful. Splunk identified both process names and their executable paths.

**Classification:** Linux Process Monitoring / Suspicious Activity Investigation.

**Note:** curl and wget are legitimate utilities. Their execution alone does not establish malicious activity. This is a monitoring demonstration using controlled commands.