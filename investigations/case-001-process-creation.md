# Case 001 — Process Creation Investigation

## Objective
Investigate a Windows process creation event using Sysmon.

## Environment
- Operating System: Windows 11
- Monitoring Tool: Microsoft Sysmon
- Log Source: Sysmon Operational

## Investigation

A Notepad process was manually launched using PowerShell.

### Event Details

- Event ID: 1
- Event Type: Process Create
- Image: `C:\WINDOWS\system32\notepad.exe`
- Parent Image: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
- Command Line: `"C:\WINDOWS\system32\notepad.exe"`

## Findings

Sysmon successfully recorded the process creation event.

PowerShell was identified as the parent process, while Notepad was the child process.

## Analyst Conclusion

The activity was manually initiated during a controlled lab test. No malicious behavior was established from this event alone.

## Skills Practiced
- Windows Event Log Analysis
- Sysmon Event ID 1
- Process Relationship Analysis
- Basic SOC Investigation
