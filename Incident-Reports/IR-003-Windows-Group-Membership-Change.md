\# IR-003: Windows Group Membership Change



\## 1. Incident Overview



| Field | Details |

|---|---|

| Incident ID | IR-003 |

| Incident Name | Windows Group Membership Change |

| Severity | Medium |

| Status | Investigated |

| Host | DEL220-Yatin |

| Event ID | 4732 |

| Event Date | 28 December 2026 |

| Event Time | 10:31:14 |

| Data Source | Windows Security Event Log |



\## 2. Detection Summary



Windows Security Event ID 4732 indicates that a member was added to a security-enabled local group.



The event was detected through Splunk monitoring of Windows Security logs stored in the `soc\_lab` index.



\## 3. Observed Evidence



\- Initiating account: Yatin Sondhi

\- Target group: SOC\_Lab\_Test\_Group

\- Group domain: DEL220-YATIN

\- Member SID: S-1-5-21-1559726173-378099719-1085493005-1004

\- Group SID: S-1-5-21-1559726173-378099719-1085493005-1005

\- Matching events: 1



The member account name was not populated in the extracted event fields.



\## 4. Splunk Detection Query



```spl

index=soc\_lab sourcetype="WinEventLog:Security" EventCode=4732

| table \_time host EventCode Account\_Name Account\_Domain Message \_raw

| sort - \_time

```



\## 5. Investigation



The event indicates a successful group membership modification on the monitored Windows endpoint.



The target group was `SOC\_Lab\_Test\_Group`, created as part of the controlled SOC lab exercise.



The event was reviewed using the raw Windows Security event data to identify the initiating account, member SID, and target group.



\## 6. Security Impact



Unauthorized additions to privileged or security-sensitive groups can result in privilege escalation or unauthorized access.



This event alone does not establish malicious activity. The target group's privileges and the authorization for the membership change should be reviewed.



\## 7. Recommended Response



1\. Verify whether the group membership change was authorized.

2\. Resolve the member SID to its corresponding Windows account.

3\. Review the target group's permissions and privileges.

4\. Remove unauthorized membership if necessary.

5\. Monitor subsequent group membership changes using Event ID 4732.



\## 8. Conclusion



Splunk successfully detected and recorded a Windows local group membership change.



The controlled lab event demonstrates the ability to monitor Windows Security Event ID 4732 and investigate group membership modifications.

