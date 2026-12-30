\# Splunk SOC Home Lab – Installation Guide



\## 1. Project Overview



This guide explains how to set up the Splunk SOC Home Lab using Splunk Enterprise on Ubuntu Server and Windows Universal Forwarder on a Windows endpoint.



The lab collects and analyzes Linux and Windows security telemetry using Splunk.



\## 2. Lab Architecture



\### Components



| Component | Configuration |

|---|---|

| Host OS | Windows 11 |

| Virtualization | Oracle VirtualBox |

| SIEM | Splunk Enterprise 10.9.0.3 |

| SIEM Server | Ubuntu Server 26.04.1 LTS |

| Endpoint | Windows 11 |

| Windows Log Collector | Splunk Universal Forwarder |

| Splunk Index | soc\_lab |



\### Network Configuration



VirtualBox NAT port forwarding:



| Host Port | Guest Port | Purpose |

|---|---|---|

| 8000 | 8000 | Splunk Web |

| 2222 | 22 | SSH |

| 9997 | 9997 | Splunk receiving |



\## 3. Ubuntu Server Preparation



1\. Create an Ubuntu Server virtual machine in VirtualBox.

2\. Configure approximately 3 GB RAM and 2 CPUs.

3\. Install Ubuntu Server.

4\. Update the operating system:



```bash

sudo apt update \&\& sudo apt upgrade -y

```



5\. Install required utilities:



```bash

sudo apt install openssh-server rsyslog auditd -y

```



6\. Verify services:



```bash

sudo systemctl status ssh

sudo systemctl status rsyslog

sudo systemctl status auditd

```



\## 4. Splunk Enterprise Installation



1\. Download the Splunk Enterprise Linux package from the official Splunk website.

2\. Transfer the package to the Ubuntu virtual machine.

3\. Install Splunk Enterprise according to the official installation instructions.

4\. Configure Splunk to run under a dedicated non-root account.



The lab installation directory is:



```text

/opt/splunk

```



Start Splunk:



```bash

sudo -u splunk /opt/splunk/bin/splunk start

```



Check its status:



```bash

sudo -u splunk /opt/splunk/bin/splunk status

```



Access Splunk Web from the Windows host:



```text

http://127.0.0.1:8000

```



\## 5. Configure the Splunk Index



1\. Log in to Splunk Web.

2\. Navigate to Settings → Indexes.

3\. Create an index named:



```text

soc\_lab

```



4\. Save the configuration.



\## 6. Linux Security Telemetry



\### Authentication Logs



Linux authentication logs are collected from:



```text

/var/log/auth.log

```



\### Audit Logs



Linux Audit telemetry is collected from:



```text

/var/log/audit/audit.log

```



\### Process Execution Auditing



Create an audit rule:



```bash

sudo tee /etc/audit/rules.d/50-soc-process.rules <<'EOF'

\-a always,exit -F arch=b64 -S execve -F auid=1000 -k soc\_process\_exec

EOF

```



Load the rule:



```bash

sudo augenrules --load

```



Verify:



```bash

sudo auditctl -l

```



Example audit search:



```bash

sudo ausearch -k soc\_process\_exec -i

```



\### Synthetic Authentication Data



The lab also uses a synthetic authentication log:



```text

/var/log/soc-lab/auth\_demo.log

```



Its Splunk input configuration is maintained in:



```text

/opt/splunk/etc/apps/soc\_lab\_inputs/local/inputs.conf

```



\## 7. Configure Splunk Receiving



1\. Open Splunk Web.

2\. Navigate to Settings → Forwarding and receiving.

3\. Select Configure receiving.

4\. Create a receiving port:



```text

9997

```



5\. Confirm that Splunk is listening:



```bash

sudo ss -lntp | grep 9997

```



\## 8. Windows Universal Forwarder Installation



1\. Download Splunk Universal Forwarder for Windows.

2\. Install it on the Windows endpoint.

3\. Configure the forwarder to send data to the Splunk receiver.



The forwarder output configuration is:



```ini

\[tcpout]

defaultGroup = default-autolb-group



\[tcpout:default-autolb-group]

server = 127.0.0.1:9997



\[tcpout-server://127.0.0.1:9997]

```



The Windows input configuration is located at:



```text

C:\\Program Files\\SplunkUniversalForwarder\\etc\\system\\local\\inputs.conf

```



Example Windows Security input:



```ini

\[WinEventLog://Security]

disabled = 0

index = soc\_lab

current\_only = 1



\[WinEventLog://System]

disabled = 0

index = soc\_lab

current\_only = 1



\[WinEventLog://Microsoft-Windows-PowerShell/Operational]

disabled = 0

index = soc\_lab

current\_only = 1

```



Restart the forwarder after configuration changes:



```powershell

Restart-Service SplunkForwarder

```



\## 9. Enable Additional Windows Auditing



\### PowerShell Script Block Logging



Configure the registry:



```powershell

New-Item -Path "HKLM:\\SOFTWARE\\Policies\\Microsoft\\Windows\\PowerShell\\ScriptBlockLogging" -Force



New-ItemProperty `

\-Path "HKLM:\\SOFTWARE\\Policies\\Microsoft\\Windows\\PowerShell\\ScriptBlockLogging" `

\-Name "EnableScriptBlockLogging" `

\-Value 1 `

\-PropertyType DWord `

\-Force

```



\### Process Creation Auditing



Enable process creation auditing:



```powershell

auditpol /set /subcategory:"Process Creation" /success:enable

```



Enable command-line inclusion:



```powershell

New-ItemProperty `

\-Path "HKLM:\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Policies\\System\\Audit" `

\-Name "ProcessCreationIncludeCmdLine\_Enabled" `

\-Value 1 `

\-PropertyType DWord `

\-Force

```



\## 10. Verify Data Ingestion



In Splunk Search, run:



\### Linux Authentication



```spl

index=soc\_lab sourcetype="linux:ssh:auth"

```



\### Linux Audit



```spl

index=soc\_lab sourcetype="linux:audit"

```



\### Windows Security



```spl

index=soc\_lab sourcetype="WinEventLog:Security"

```



\### Windows PowerShell



```spl

index=soc\_lab sourcetype="WinEventLog:Microsoft-Windows-PowerShell/Operational"

```



\### Windows Process Creation



```spl

index=soc\_lab sourcetype="WinEventLog:Security" EventCode=4688

```



\## 11. Troubleshooting



\### Splunk service status



```bash

sudo -u splunk /opt/splunk/bin/splunk status

```



\### Check receiving port



```bash

sudo ss -lntp | grep 9997

```



\### Windows forwarder service



```powershell

Get-Service SplunkForwarder

```



\### Check Windows connectivity



```powershell

Test-NetConnection 127.0.0.1 -Port 9997

```



\### Inspect effective Windows input configuration



```powershell

\& "C:\\Program Files\\SplunkUniversalForwarder\\bin\\splunk.exe" btool inputs list --debug

```



\## 12. Security and Lab Limitations



\- This project is designed for controlled lab and educational use.

\- Test events are generated only on lab systems.

\- Some detection rules have been prepared but have not produced matching events.

\- Keyword-based detections require analyst investigation and do not independently prove malicious activity.

\- The lab uses a local VirtualBox NAT configuration and is not intended as a production deployment.



\## 13. Official References



\- Splunk Enterprise Documentation: https://docs.splunk.com/Documentation/Splunk

\- Splunk Universal Forwarder Documentation: https://docs.splunk.com/Documentation/Forwarder

\- Linux Audit Documentation: https://github.com/linux-audit/audit-documentation

