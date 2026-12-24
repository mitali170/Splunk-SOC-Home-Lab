\# Splunk Detection Rules



\## 1. Brute-Force Authentication Detection



\*\*Objective:\*\* Identify repeated failed authentication attempts.



\*\*Data Source:\*\* Synthetic authentication logs.



\*\*Index:\*\* `soc\_lab`



\*\*Sourcetype:\*\* `soc:auth\_demo`



\*\*Detection Logic:\*\*

\- Filter failed authentication events.

\- Group events by source IP and username.

\- Count failed attempts.

\- Flag activity with three or more failures.



\*\*Threshold:\*\* 3 failed attempts.



\*\*Test Result:\*\* Successfully detected 3 failed attempts from 192.0.2.10 targeting username alice.



\*\*Status:\*\* Tested successfully.



\*\*Note:\*\* This detection was validated using synthetic lab events.

