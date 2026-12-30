### \### 13. Windows Suspicious Process Execution

### 

### \- \*\*Source:\*\* Windows Security Event Log

### \- \*\*Event ID:\*\* 4688

### \- \*\*Purpose:\*\* Identifies execution of commonly abused Windows utilities, including PowerShell, CMD, MSHTA, and Regsvr32.

### \- \*\*Fields:\*\* Host, process path, execution count, parent process, and command line.

### \- \*\*Status:\*\* Tested successfully in the lab.

### \- \*\*Note:\*\* These utilities can be legitimate. Investigate their parent process and command-line arguments before classifying activity as suspicious.

### \- \*\*SPL File:\*\* `windows-suspicious-process-execution.spl`

