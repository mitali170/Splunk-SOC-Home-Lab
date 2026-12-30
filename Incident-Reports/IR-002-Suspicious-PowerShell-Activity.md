\# IR-002: Suspicious PowerShell Activity Investigation



\## Incident Overview



| Field | Details |

|---|---|

| Incident ID | IR-002 |

| Category | Windows PowerShell Activity |

| Severity | Low — Initial Assessment |

| Status | Investigated — Monitoring Recommended |

| Host | DEL220-Yatin |

| Event ID | 4104 |

| Detection Source | Splunk SOC Home Lab |



\## Observed Evidence



A Splunk search returned three matching PowerShell Script Block Logging events.



Confirmed visible evidence:



\- Event ID: 4104

\- Host: DEL220-Yatin

\- Timestamp: 30 December 2026, 05:52:40 (Splunk event time)

\- Script content: `Write-Output "ExecutionPolicy Bypass"`



The search also matched the terms `Invoke-WebRequest` and `EncodedCommand`. The full contents of all matching events were not captured in the available screenshot.



\## Splunk Detection Query



```spl

index=soc\_lab sourcetype="WinEventLog:Microsoft-Windows-PowerShell/Operational" EventCode=4104

| eval script\_content=if(len(trim(ScriptBlockText))>0,ScriptBlockText,Message)

| eval script\_lower=lower(script\_content)

| where match(script\_lower,"(encodedcommand|frombase64string|downloadstring|invoke-webrequest|start-bitstransfer|executionpolicy\\s+bypass|windowstyle\\s+hidden|invoke-expression)")

| table \_time host EventCode script\_content

| sort - \_time

```



\## Investigation and Analysis



PowerShell Script Block Logging records script content processed by PowerShell.



Certain strings, including encoded-command options, download-related commands and execution-policy bypass references, can warrant investigation.



However, matching a keyword does not prove that a malicious command was executed or that a payload was downloaded.



The visible test string was generated using a controlled `Write-Output` command. This demonstrates that the logging and keyword-search pipeline can identify test content.



\## Impact Assessment



No confirmed compromise, unauthorized download or malicious payload execution has been established from the available evidence.



\## Recommended Actions



1\. Review the complete ScriptBlockText for each matching event.

2\. Correlate events with Windows Event ID 4688 process creation records.

3\. Review parent processes and command-line arguments.

4\. Check for related network activity if available.

5\. Escalate only when additional evidence supports malicious activity.



\## Conclusion



The lab successfully detected controlled PowerShell test strings using Event ID 4104.



The incident is documented as a suspicious-pattern detection exercise, not a confirmed security compromise.



\## Evidence Limitations



Only one matching script string was fully visible in the supplied screenshot. The complete content of the other matching events was not independently verified.

