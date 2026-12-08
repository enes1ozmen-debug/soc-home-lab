# Case 004 — Brute Force Detection

## Objective
Identify repeated failed authentication attempts and understand how brute-force attacks can be detected using SIEM tools.

## Environment
- Operating System: Windows 11
- SIEM: Splunk Enterprise
- Log Source: Windows Security Logs
- Event ID: 4625 (Failed Logon)

## Detection Logic

Repeated failed logon attempts within a short period may indicate a brute-force attack.

The following SPL query groups failed logon events by account:

```spl
index=* EventCode=4625
| stats count by "Hesap Adı"
| sort - count
```

## Investigation Methodology
1. Collected Windows Security Events in Splunk.
2. Filtered Event ID 4625 records.
3. Grouped failed logon events by account name.
4. Reviewed event timestamps to identify repeated attempts.
5. Evaluated the activity in the context of a controlled lab environment.

## Findings
Repeated failed authentication events were identified in the Windows Security logs.

The investigation demonstrated how Splunk can be used to search, group, and analyze authentication failures.

## MITRE ATT&CK Mapping
- Tactic: Credential Access
- Technique: T1110 — Brute Force

## Analyst Conclusion
Repeated failed logon events can be an indicator of brute-force activity.

However, failed authentication events alone do not confirm an attack. Additional context, such as source address, account activity, and event frequency, is required.

## Skills Practiced
- Splunk SPL
- Windows Event ID 4625
- Authentication Monitoring
- Brute-Force Detection Concepts
- MITRE ATT&CK Mapping

## Disclaimer
This investigation was conducted in a controlled personal lab environment for educational purposes.
