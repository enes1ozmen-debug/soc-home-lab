# SOC Home Lab — Enes

A hands-on cybersecurity portfolio focused on Security Operations Center (SOC) analysis, Windows security monitoring, SIEM investigations, network traffic analysis, and detection engineering.

## About This Lab

This repository documents practical cybersecurity investigations performed in a controlled Windows 11 environment.

The goal is to develop practical skills in security monitoring, log analysis, network traffic analysis, threat detection, and incident investigation.

## Tools & Technologies

| Category | Tools |
|---|---|
| SIEM | Splunk Enterprise |
| Endpoint Monitoring | Microsoft Sysmon |
| Log Analysis | Windows Event Viewer |
| Network Analysis | Wireshark |
| Detection Rules | Sigma |
| Framework | MITRE ATT&CK |
| Operating System | Windows 11 |

## Investigations

| Case | Investigation |
|---|---|
| 001 | Process Creation Investigation |
| 002 | Failed Logon Investigation |
| 003 | Repeated Failed Logons |
| 004 | Brute Force Detection |
| 005 | Network Traffic Investigation — DNS |
| 006 | TCP Connection Analysis |
| 004 | Brute Force Detection |
| 005 | Network Traffic Investigation — DNS |
| 006 | TCP Connection Analysis |
| 007 | Suspicious Process Investigation |
## Detection Engineering

- Windows Failed Logon Detection
- Sigma Rule Development
- Splunk SPL Queries
- Authentication Monitoring
- Failed Logon Threshold Testing

## Incident Response

- Brute Force Response Playbook
- Initial Alert Triage
- Investigation and Evidence Collection
- Containment and Recovery Procedures

## Skills Practiced

- SIEM Operations
- Windows Event Log Analysis
- Authentication Monitoring
- Process Investigation
- Network Traffic Analysis
- DNS Analysis
- TCP Connection Analysis
- Brute-Force Detection Concepts
- Basic Detection Engineering
- Incident Response Documentation

## Project Structure

```text
soc-home-lab/
├── investigations/
│   ├── case-001-process-creation.md
│   ├── case-002-failed-logon.md
│   ├── case-003-repeated-failed-logons.md
│   ├── case-004-brute-force-detection.md
│   ├── case-005-network-traffic-investigation.md
│   └── case-006-tcp-connection-analysis.md
├── detection-rules/
│   ├── README.md
│   └── failed-logon-threshold.yml
├── playbooks/
│   └── brute-force-response.md
└── splunk/
    └── README.md
```

## Disclaimer

All investigations and testing activities are conducted in a controlled personal lab environment for educational purposes.

---
