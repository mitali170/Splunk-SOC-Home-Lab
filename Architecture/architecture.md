# Splunk SOC Home Lab Architecture



## 1. Overview



This project implements a basic Security Operations Center (SOC) monitoring environment using Splunk Enterprise.



The lab collects security telemetry from Linux and Windows systems, centralizes the events in Splunk, and uses Search Processing Language (SPL) detections, dashboards and scheduled alerts to support security monitoring and investigation.



## 2. Infrastructure



| Component | Description |

|---|---|

| Host Operating System | Windows 11 |

| Virtualization Platform | Oracle VirtualBox |

| SIEM Server | Ubuntu Server 26.04.1 LTS |

| SIEM Platform | Splunk Enterprise 10.9.0.3 |

| Windows Endpoint | Windows 11 |

| Windows Log Collector | Splunk Universal Forwarder |

| Linux Telemetry | Linux authentication logs and Audit logs |

| Splunk Index | `soc_lab` |



## 3. Network Architecture



The Ubuntu Splunk server runs inside VirtualBox using NAT networking.



The following NAT port-forwarding rules provide connectivity between the Windows host and Ubuntu guest:



| Host Address | Host Port | Guest Port | Purpose |

|---|---:|---:|---|

| 127.0.0.1 | 8000 | 8000 | Splunk Web |

| 127.0.0.1 | 2222 | 22 | SSH administration |

| 127.0.0.1 | 9997 | 9997 | Splunk receiving |



Splunk Web is accessed from the Windows host using:



`http://127.0.0.1:8000`



The Windows Universal Forwarder sends telemetry to the Splunk receiving service through TCP port 9997.



## 4. Architecture Components



### 4.1 Splunk Enterprise Server



The Ubuntu Server virtual machine hosts Splunk Enterprise.



Responsibilities:



- Receive forwarded Windows security events.

- Monitor configured Linux log files.

- Index incoming security telemetry.

- Execute SPL detection searches.

- Generate dashboards and scheduled alerts.

- Support security investigation and analysis.



### 4.2 Windows Endpoint



The Windows endpoint generates security telemetry through Windows Event Logging.



Collected sources include:



- Windows Security Event Log.

- Windows System Event Log.

- PowerShell Operational Event Log.



Important monitored event IDs include:



- 4625 â€“ Failed logon.

- 4672 â€“ Special privileges assigned.

- 4688 â€“ Process creation.

- 4720 â€“ User account creation.

- 4726 â€“ User account deletion.

- 4732 â€“ Security group membership change.

- 4104 â€“ PowerShell script block logging.



The Splunk Universal Forwarder collects the configured Windows event channels and forwards events to Splunk Enterprise.



### 4.3 Linux Telemetry



Linux security telemetry is collected from the Ubuntu environment.



Sources include:



- `/var/log/auth.log`

- `/var/log/audit/audit.log`

- Synthetic authentication demonstration log.



Linux Audit monitors configured process execution activity, supporting investigation of commands executed on the system.



## 5. Data Flow



1. Windows and Linux systems generate security events.

2. Windows Universal Forwarder collects configured Windows Event Logs.

3. The Windows forwarder sends events to the Splunk receiving port.

4. Splunk Enterprise monitors configured Linux log files.

5. Incoming telemetry is stored in the `soc_lab` index.

6. SPL searches identify suspicious patterns and security events.

7. Dashboards visualize security activity.

8. Scheduled alerts evaluate configured detection searches.



## 6. Detection Engineering



The project contains 20 SPL detection and investigation searches covering:



- Linux authentication brute-force activity.

- Linux SSH authentication failures.

- Linux suspicious process execution.

- Windows failed logons and brute-force patterns.

- Windows account lifecycle events.

- Windows group membership changes.

- Windows privileged logons.

- Windows process creation.

- PowerShell script block activity.

- Suspicious command-line and PowerShell activity.

- Windows security log clearing and account lockouts.



Some rules have been validated with controlled lab events, while others are documented but have not yet produced matching events.



## 7. Dashboards and Monitoring



The lab includes three dashboard areas:



1. SOC Overview Dashboard.

2. Windows Security Dashboard.

3. Linux Security Dashboard.



Scheduled searches support monitoring of selected Windows and Linux security activities.



## 8. Project Scope and Limitations



This project is an educational SOC home lab designed for detection engineering, SIEM administration and security investigation practice.



Limitations:



- The environment uses a local VirtualBox NAT network.

- The lab is not designed for production-scale log ingestion.

- Some events are generated through controlled testing.

- Detection matches require analyst investigation and do not independently prove malicious activity.

- Detection coverage depends on enabled audit policies and available telemetry.



## 9. Architecture Summary



The lab demonstrates centralized security monitoring using Splunk Enterprise, Windows Universal Forwarder, Linux Audit and authentication telemetry, SPL detections, dashboards and scheduled alerts.



It provides practical experience in SIEM deployment, log collection, detection development and SOC investigation workflows.


