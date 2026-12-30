### \# Splunk SOC Home Lab

### 

### A hands-on Security Operations Center (SOC) home lab built using Splunk Enterprise, Ubuntu Server, and Windows 11. This project demonstrates centralized log collection, security monitoring, SPL-based threat detection, dashboards, alerting, and incident investigation.

### 

### \## Project Overview

### 

### The objective of this project is to build a practical SOC monitoring environment that collects security telemetry from Windows and Linux systems and uses Splunk to identify suspicious activities.

### 

### \### Key Capabilities

### 

### \- Centralized log collection and monitoring.

### \- Windows Security Event Log monitoring.

### \- Linux authentication and audit log monitoring.

### \- PowerShell Script Block Logging.

### \- Windows process creation monitoring.

### \- SPL-based security detection rules.

### \- SOC dashboards for security visibility.

### \- Scheduled security alerts.

### \- Incident investigation and documentation.

### 

### \## Lab Architecture

### 

### | Component | Details |

### |---|---|

### | Host Operating System | Windows 11 |

### | Virtualization | Oracle VirtualBox |

### | SIEM Platform | Splunk Enterprise 10.9.0.3 |

### | SIEM Server | Ubuntu Server 26.04.1 LTS |

### | Windows Endpoint | Windows 11 |

### | Windows Log Collector | Splunk Universal Forwarder |

### | Linux Log Sources | auth.log and audit.log |

### | Splunk Index | soc\_lab |

### | Splunk Receiving Port | 9997 |

### | Splunk Web Interface | Port 8000 |

### 

### \### Architecture Flow

### 

### 1\. Windows 11 generates Security, System, and PowerShell Operational events.

### 2\. Splunk Universal Forwarder collects Windows event logs.

### 3\. Ubuntu Server generates authentication and audit telemetry.

### 4\. Splunk receives and indexes the collected logs.

### 5\. SPL detection rules identify security-relevant activities.

### 6\. Dashboards and alerts provide monitoring and investigation capabilities.

### 

### \## Data Sources

### 

### | Operating System | Log Source | Sourcetype |

### |---|---|---|

### | Windows | Security Event Log | WinEventLog:Security |

### | Windows | System Event Log | WinEventLog:System |

### | Windows | PowerShell Operational | WinEventLog:Microsoft-Windows-PowerShell/Operational |

### | Linux | Audit Log | linux:audit |

### | Linux | SSH Authentication | linux:ssh:auth |

### 

### All lab telemetry is stored in the `soc\_lab` index.

### 

### \## Detection Rules

### 

### The repository includes SPL detections covering Windows and Linux security events.

### 

### \### Linux Detection Rules

### 

### \- Linux brute-force authentication detection.

### \- Linux SSH brute-force detection.

### \- Suspicious Linux process execution.

### 

### \### Windows Detection Rules

### 

### \- Failed logon detection (Event ID 4625).

### \- Windows brute-force detection.

### \- Privileged logon detection (Event ID 4672).

### \- Suspicious process execution.

### \- Process creation monitoring (Event ID 4688).

### \- PowerShell Script Block monitoring (Event ID 4104).

### \- Suspicious PowerShell activity.

### \- PowerShell download activity.

### \- Suspicious command-line activity.

### \- User account creation (Event ID 4720).

### \- User account lifecycle monitoring.

### \- User account deletion (Event ID 4726).

### \- Account lockout monitoring (Event ID 4740).

### \- Security log cleared monitoring (Event ID 1102).

### \- Audit policy change monitoring (Event ID 4719).

### \- Security group membership change monitoring (Event ID 4732 and related events).

### 

### See the \[Detection Rules](Detection-Rules/README.md) directory for individual SPL queries.

### 

### Note: Some detections are documented but have not been triggered by a controlled test event. Detection availability does not imply that malicious activity has occurred.

### 

### \## SOC Dashboards

### 

### The project includes dashboards for monitoring Windows and Linux security telemetry.

### 

### \- SOC Overview Dashboard

### \- Windows Security Dashboard

### \- Linux Security Dashboard

### 

### Dashboard screenshots:

### 

### \### SOC Overview Dashboard

### 

### !\[SOC Overview Dashboard](Screenshots/Dashboard/SOC-Dashboard-Overview.png.png)

### 

### \### SOC Dashboard and Alerts

### 

### !\[SOC Dashboard and Alerts](Screenshots/Dashboard/SOC-Dashboard-Alerts.png.png)

### 

### \## Alerting

### 

### Scheduled Splunk alerts have been configured for selected security detections, including:

### 

### \- Windows brute-force activity.

### \- Suspicious PowerShell activity.

### \- Linux SSH brute-force activity.

### \- Windows audit policy changes.

### \- Windows account and group membership changes.

### 

### Alert execution and triggering depend on the configured search schedule, time range, and trigger conditions.

### 

### \## Incident Reports

### 

### The project contains documented investigations based on observed lab events.

### 

### | Incident ID | Incident | Event |

### |---|---|---|

### | IR-001 | Windows Failed Logon | 4625 |

### | IR-002 | Suspicious PowerShell Activity | 4104 |

### | IR-003 | Windows Group Membership Change | 4732 |

### 

### See the \[Incident Reports](Incident-Reports/README.md) directory for investigation details.

### 

### \## Repository Structure

### 

### ```text

### Splunk-SOC-Home-Lab/

### │

### ├── Architecture/

### │   └── architecture.md

### │

### ├── Configuration/

### │   ├── index-configuration.md

### │   └── inputs.conf

### │

### ├── Detection-Rules/

### │   ├── Linux detection rules

### │   ├── Windows detection rules

### │   └── README.md

### │

### ├── Incident-Reports/

### │   ├── IR-001-Windows-Failed-Logon.md

### │   ├── IR-002-Suspicious-PowerShell-Activity.md

### │   ├── IR-003-Windows-Group-Membership-Change.md

### │   └── README.md

### │

### ├── Installation/

### │   └── installation-guide.md

### │

### ├── Screenshots/

### │   └── Dashboard/

### │

### └── README.md

### ```

### 

### \## Installation and Setup

### 

### Refer to the \[Installation Guide](Installation/installation-guide.md) for the lab setup and configuration steps.

### 

### The project uses:

### 

### \- Ubuntu Server as the Splunk Enterprise server.

### \- Windows 11 as the monitored endpoint.

### \- Splunk Universal Forwarder for Windows telemetry forwarding.

### \- Linux audit and authentication logs for Linux monitoring.

### 

### \## Skills Demonstrated

### 

### \- Security Information and Event Management (SIEM)

### \- Splunk Enterprise Administration

### \- SPL Query Development

### \- Windows Security Event Analysis

### \- Linux Log Analysis

### \- Security Monitoring and Threat Detection

### \- PowerShell Logging and Monitoring

### \- Windows Auditing

### \- Incident Investigation

### \- SOC Dashboard Development

### \- Security Alert Configuration

### 

### \## Disclaimer

### 

### This repository is intended for educational and defensive cybersecurity purposes. All testing and generated security events were performed in a controlled home lab environment.

### 

### The detections are designed to support investigation and should not be treated as proof of malicious activity without further analysis.

