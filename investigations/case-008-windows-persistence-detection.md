# Case 008 — Windows Persistence Detection

## Objective

Understand Windows persistence mechanisms and identify how applications can configure themselves to run automatically when a user logs in or the system starts.

## Environment

- Operating System: Windows 11
- Analysis Tools: Windows PowerShell, Windows Registry
- Investigation Type: Persistence Mechanism Review

## Persistence Techniques Reviewed

### 1. Registry Run Keys

Windows Registry Run keys allow applications to start automatically when a user logs in.

Common locations:

- `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`
- `HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run`

### 2. Startup Folder

Applications and shortcuts placed in Startup folders can execute automatically during user logon.

### 3. Scheduled Tasks

Windows Scheduled Tasks can execute programs or scripts automatically based on configured triggers.

## Security Considerations

Persistence mechanisms are used by legitimate applications as well as malicious software.

Unexpected executable paths, suspicious scripts, unusual task names, and unauthorized registry modifications may require further investigation.

## Detection Approach

- Review Registry Run keys.
- Inspect Windows Startup folders.
- Review scheduled tasks.
- Verify executable paths and digital signatures.
- Investigate unexpected changes and execution behavior.

## Analyst Conclusion

Persistence mechanisms are important areas of investigation in Windows security monitoring.

The presence of an automatic startup entry does not automatically indicate malicious activity. Context and supporting evidence are required before classifying an event as suspicious.

## Skills Practiced

- Windows Persistence Concepts
- Registry Analysis
- Startup Mechanism Investigation
- Scheduled Task Analysis
- Security Monitoring

## MITRE ATT&CK

- T1547 — Boot or Logon Autostart Execution
- T1053 — Scheduled Task/Job

## Disclaimer

This document describes defensive security analysis concepts in a controlled personal lab environment for educational purposes.
