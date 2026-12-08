# Incident Response Playbook — Brute Force Attack

## 1. Purpose
This playbook describes the basic response process for investigating suspected brute-force activity in a Windows environment.

## 2. Detection Indicators
- Multiple failed logon events (Event ID 4625).
- Repeated authentication failures targeting the same account.
- Unusual source IP addresses.
- Successful logon events following repeated failures.

## 3. Initial Triage
1. Identify the affected account.
2. Review the timestamps of failed logon events.
3. Identify the source IP address.
4. Check for successful logons around the same period.
5. Determine whether the activity is expected or suspicious.

## 4. Investigation
- Review Windows Security Logs.
- Correlate Event ID 4625 with successful logon events (Event ID 4624).
- Examine source addresses and logon types.
- Search for related activity in the SIEM.
- Document all relevant evidence.

## 5. Containment
If malicious activity is confirmed and containment is authorized:
- Follow the organization's account-lockout and password-reset procedures.
- Block malicious source addresses where appropriate and authorized.
- Escalate suspected account compromise to the security team.
- Preserve relevant logs and evidence.

## 6. Recovery
- Verify
