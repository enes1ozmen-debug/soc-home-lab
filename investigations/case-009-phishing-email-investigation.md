# Case 009 — Phishing Email Investigation

## Objective

Understand how SOC analysts investigate suspicious emails and identify potential phishing indicators.

## Investigation Scope

This case focuses on analyzing email characteristics, identifying suspicious indicators, and documenting potential phishing activity.

## Key Indicators

| Indicator | Description |
|---|---|
| Sender Address | Unexpected or misleading sender identity |
| Reply-To | Different reply address from the sender |
| Subject | Urgent or unusual language |
| Links | Suspicious or misleading URLs |
| Attachments | Unexpected or potentially dangerous files |
| Email Headers | Authentication and routing information |

## Investigation Methodology

1. Review the sender address and display name.
2. Inspect the Reply-To field.
3. Examine email subject and message content.
4. Identify suspicious links without opening them.
5. Review attachment names and file types without executing them.
6. Examine available email authentication results.
7. Document indicators and assess the risk.

## Common Phishing Indicators

- Requests for passwords or sensitive information.
- Unexpected attachments.
- Urgent payment or account verification requests.
- Lookalike domains.
- Links that do not match the claimed organization.

## Analyst Conclusion

Phishing investigations require examining multiple indicators rather than relying on a single suspicious characteristic.

A suspicious email should be documented and escalated according to the organization's incident response procedures.

## Skills Practiced

- Email Security Analysis
- Phishing Detection
- URL Inspection
- Email Header Analysis
- Security Incident Documentation

## MITRE ATT&CK

- T1566 — Phishing
- T1566.001 — Spearphishing Attachment
- T1566.002 — Spearphishing Link

## Disclaimer

This document describes defensive email security investigation methods for educational purposes.
