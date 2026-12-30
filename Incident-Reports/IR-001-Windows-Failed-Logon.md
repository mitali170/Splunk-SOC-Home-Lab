\# IR-001: Windows Failed Logon Investigation



\## Incident Overview



| Field | Details |

|---|---|

| Incident ID | IR-001 |

| Category | Windows Authentication |

| Severity | Low — Initial Assessment |

| Status | Investigated — Monitoring Recommended |

| Host | DEL220-Yatin |

| Event ID | 4625 |

| Detection Source | Splunk SOC Home Lab |



\## Observed Evidence



Two Windows Security Event ID 4625 records were returned by Splunk.



The displayed event details include:



\- Account: Yatin Sondhi

\- Logon Type: 2 (Interactive)

\- Failure Reason: Unknown user name or bad password

\- Source IP: Unknown

\- Observed timestamp: 29 December 2026, 16:10:32



\## Splunk Detection Query



```spl

index=soc\_lab sourcetype="WinEventLog:Security" EventCode=4625

| eval attempted\_account=mvindex(Account\_Name,1)

| eval source\_ip=coalesce(IpAddress,"Unknown")

| table \_time host attempted\_account source\_ip Logon\_Type Failure\_Reason Message

| sort - \_time

```



\## Investigation and Analysis



Event ID 4625 indicates an unsuccessful Windows logon attempt.



The observed Logon Type 2 indicates an interactive logon attempt. The available evidence does not identify a remote source IP or establish repeated authentication attempts at a rate consistent with brute-force activity.



Possible explanations include an incorrect password or an unsuccessful local sign-in.



\## Impact Assessment



No successful unauthorized access has been established from the available evidence.



\## Recommended Actions



1\. Review surrounding authentication events.

2\. Check whether the account owner recognizes the failed sign-in.

3\. Review successful logons around the same time.

4\. Monitor for repeated failures or unusual account activity.

5\. Escalate if additional evidence indicates unauthorized access.



\## Conclusion



The event is documented as a low-severity authentication anomaly. There is insufficient evidence to classify it as a confirmed brute-force attack.



\## Evidence Limitations



The source IP was unavailable in the extracted field. The investigation is limited to the events and fields currently ingested into the lab.

