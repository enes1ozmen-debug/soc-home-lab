
# Case 003 — Repeated Failed Logon Investigation

## Objective
Investigate repeated failed Windows logon attempts and identify patterns that may indicate brute-force activity.

## Environment
- Operating System: Windows 11
- Log Source: Windows Security
- Event ID: 4625

## Observed Activity
- Total Failed Logon Events: 4
- Initial Events: 2
- Additional Events: 2
- Time Between Groups: Approximately 8 minutes
- Account Name: Same account
- Source Address: Same local address (::1)

## Analysis
Four failed logon events were identified in Windows Security Logs.

The events involved the same account and source address.

Two additional failed logon events were generated during a controlled laboratory test.

## Findings
Repeated failed authentication attempts were successfully detected.

The activity originated from the local machine.

The events were generated intentionally as part of a controlled test.

## Analyst Conclusion
The observed pattern demonstrates how repeated failed logon attempts can be identified using Windows Event ID 4625.

Although repeated failures can be an indicator of brute-force activity, this controlled test does not represent a confirmed attack.

## Skills Practiced
- Windows Security Event Analysis
- Event ID 4625
- Failed Logon Investigation
- Brute-Force Detection Concepts
- Basic Threat Analysis
