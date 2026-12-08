# Case 015 — Indicator of Compromise (IOC) Analysis

## Objective
Understand how SOC analysts identify, document, and evaluate Indicators of Compromise (IOCs).

## IOC Types

| IOC Type | Description |
|---|---|
| IP Address | Network address associated with suspicious activity |
| Domain | Domain potentially associated with malicious infrastructure |
| File Hash | Unique fingerprint used to identify a file |
| URL | Web address associated with potentially malicious content |
| File Name | Name associated with a suspicious file |

## Investigation Scenario

A hypothetical security alert contains the following indicators:

| Indicator | Example | Assessment |
|---|---|---|
| IP Address | 203.0.113.10 | Documentation address |
| Domain | example.invalid | Reserved example domain |
| File Hash | Not provided | Not evaluated |
| URL | https://example.invalid/test | Reserved example URL |

## Investigation Methodology

1. Identify the IOC type.
2. Validate the indicator format.
3. Check relevant threat intelligence sources.
4. Review associated endpoint and network logs.
5. Correlate indicators with other security events.
6. Document findings and confidence levels.

## Analyst Assessment

The indicators in this exercise are reserved example values and are not confirmed malicious indicators.

No real threat intelligence verdict or security incident is claimed.

## Recommended Tools

- VirusTotal
- AbuseIPDB
- URLhaus
- AlienVault OTX

## Conclusion

IOC analysis helps SOC analysts investigate suspicious network and endpoint activity.

Indicators must be validated and correlated with additional evidence before being classified as malicious.

## Disclaimer

This is an educational IOC analysis exercise using reserved example indicators. No real malicious infrastructure was investigated.
