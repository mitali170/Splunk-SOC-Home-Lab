\# Splunk SOC Home Lab Architecture



\## 1. Overview



The lab is designed to simulate a basic Security Operations Center (SOC) environment using Splunk Enterprise.



\## 2. Infrastructure



| Component | Description |

|---|---|

| Windows 11 | Host operating system |

| VirtualBox | Virtualization platform |

| Ubuntu Server | Splunk SIEM server |

| Splunk Enterprise | Centralized log analysis |

| Windows Endpoint | Windows security event source |

| Linux Endpoint | Linux authentication event source |



\## 3. Data Flow



1\. Endpoints generate security events.

2\. Splunk Universal Forwarder collects endpoint logs.

3\. Events are forwarded to Splunk Enterprise.

4\. Splunk indexes the incoming data.

5\. SPL searches identify suspicious activities.

6\. SOC dashboards visualize security events.



\## 4. Detection Scenarios



\- Windows failed authentication.

\- Linux SSH brute-force attempts.

\- Suspicious process execution.



\## 5. Project Scope



This is an educational SIEM lab designed for cybersecurity learning, detection engineering, and SOC investigation practice.

