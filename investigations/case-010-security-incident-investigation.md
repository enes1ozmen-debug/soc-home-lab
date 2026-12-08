# Case 010 — Security Incident Investigation Report

## Objective

Demonstrate a structured SOC investigation workflow by combining endpoint monitoring, authentication log analysis, network traffic analysis, and incident response documentation.

## Environment

- Operating System: Windows 11
- SIEM: Splunk Enterprise
- Endpoint Monitoring: Microsoft Sysmon
- Log Analysis: Windows Event Viewer
- Network Analysis: Wireshark

## Investigation Areas

### 1. Authentication Monitoring

- Review Windows failed logon events (Event ID 4625).
- Identify repeated authentication failures.
- Analyze account names and event timestamps.
- Use Splunk searches to summarize failed logons.

### 2. Process Investigation

- Review Sysmon Event ID 1.
- Examine executable paths and command-line arguments.
- Analyze parent-child process relationships.
- Identify processes requiring further investigation.

### 3. Network Traffic Analysis

- Review DNS queries and responses.
- Examine TCP connection initiation attempts.
- Identify source and destination ports.
- Evaluate observed traffic in context.

### 4. Incident Response

- Document relevant evidence.
- Assess potential impact.
- Identify false-positive possibilities.
- Recommend appropriate investigation and containment steps.

## Tools and Queries

Splunk failed logon search:

```spl
index=* EventCode=4625
| stats count by "Hesap Adı"
| sort - count
```

Wireshark TCP SYN filter:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

## Key Lessons

- A single security event does not automatically confirm an attack.
- Process relationships provide valuable investigation context.
- Network traffic should be evaluated using multiple indicators.
- Detection rules require testing and tuning.
- Incident conclusions must be supported by evidence.

## Analyst Conclusion

This project combines practical SOC investigation techniques across Windows security logs, endpoint process monitoring, and network traffic analysis.

Findings should be evaluated in context, and suspicious activity should be escalated only when supported by sufficient evidence.

## Skills Demonstrated

- SIEM Analysis
- Windows Event Log Investigation
- Sysmon Analysis
- Network Traffic Analysis
- Splunk SPL
- Detection Engineering
- Incident Response Documentation
- Security Investigation Reporting

## Disclaimer

This project is based on educational investigations performed in a controlled personal lab environment. It does not represent a real-world security incident.

---
