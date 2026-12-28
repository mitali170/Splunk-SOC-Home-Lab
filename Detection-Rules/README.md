## Detection 2: Linux SSH Brute-Force Detection

**Objective:** Identify repeated failed SSH authentication attempts that may indicate brute-force activity.

**Log Source:** `/var/log/auth.log`

**Splunk Index:** `soc_lab`

**Sourcetype:** `linux:ssh:auth`

**Detection Logic:**
- Search for SSH events containing `Failed password`.
- Extract the attempted username and source IP.
- Count failed attempts by source IP and username.
- Generate detection results when failed attempts reach or exceed 5.

**Test Scenario:**
- Generated controlled failed SSH login attempts against the lab Ubuntu VM.
- Target username: `invaliduser`
- Source IP: `10.0.2.2`
- Observed failed attempts: 31

**Result:** Successful. Splunk identified 31 failed authentication attempts from the same source IP against the same username.

**Detection Threshold:** 5 failed attempts.

**Classification:** Authentication / Potential Brute-Force Activity.

**Note:** This was a controlled lab simulation, not a real-world attack.