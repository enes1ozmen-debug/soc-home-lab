# Detection Rules

This directory contains security detection rules developed as part of my SOC Home Lab.

## Available Rules

### 1. Windows Failed Logon Detection

**File:** `failed-logon-threshold.yml`

- **Format:** Sigma
- **Log Source:** Windows Security
- **Event ID:** 4625
- **MITRE ATT&CK:** T1110 — Brute Force
- **Severity:** Low
- **Status:** Experimental

### Detection Purpose

Identifies Windows failed logon events that may be relevant to authentication investigations.

### Testing

The rule was developed alongside a Splunk investigation using Windows Security logs.

A separate SPL query was used to group failed logon events into five-minute intervals and identify accounts with three or more failures.

The controlled lab test did not reach this threshold.

### Limitations

The current Sigma rule matches individual Event ID 4625 events. It does not independently implement the five-minute event threshold.

Further development will focus on correlation logic and reducing false positives.

## Tools and Skills

- Sigma
- Splunk Enterprise
- Search Processing Language (SPL)
- Windows Security Logs
- MITRE ATT&CK
