# Case 012 — Incident Ticket Documentation

## Incident Summary
| Field | Details |
|---|---|
| Incident ID | SOC-2026-001 |
| Alert Name | Multiple Failed Logon Attempts |
| Event ID | 4625 |
| Severity | Low |
| Status | Closed |
| Analyst | Enes |
| Environment | Windows 11 Lab |

## Alert Description
Multiple failed Windows authentication attempts were observed during security log analysis.

## Evidence
- Windows Security Event ID: 4625
- Log Source: Windows Security Event Log
- Detection Tool: Splunk Enterprise
- Detection Threshold: 3 failures within 5 minutes
- Observed Activity: 2 failures per account in each observed time window

## Investigation Actions
1. Reviewed Windows Security Event ID 4625.
2. Identified failed authentication events.
3. Grouped events by account and 5-minute time windows.
4. Evaluated the configured detection threshold.
5. Documented the investigation outcome.

## Analyst Assessment
The configured detection threshold was not reached in the observed time windows.

No confirmed account compromise was identified from the available evidence.

## Resolution
**Outcome:** Informational activity

**Action Taken:** No containment action required.

**Reason:** Available evidence did not meet the configured alert threshold or establish a confirmed security incident.

## Lessons Learned
- Security alerts must be validated before escalation.
- Failed authentication events require contextual analysis.
- Incident documentation should clearly distinguish observed facts from assumptions.

## Disclaimer
This is an educational incident documentation exercise based on a controlled personal lab environment. It does not represent a real-world security incident.
