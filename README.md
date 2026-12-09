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

### Hands-on Lab Investigations

| Case | Investigation | Evidence |
|---|---|---|
| 001 | Process Creation Investigation | Sysmon Event ID 1 |
| 002 | Failed Logon Investigation | Windows Event ID 4625 |
| 003 | Repeated Failed Logons | Security Event Logs |
| 004 | Brute Force Detection | Splunk SPL |
| 005 | DNS Traffic Investigation | Wireshark |
| 006 | TCP Connection Analysis | Wireshark TCP |
| 007 | Suspicious Process Investigation | Sysmon and Splunk |

### Threat Intelligence

| Case | Investigation | Source |
|---|---|---|
| 016 | Real-World IOC Analysis | URLhaus |

### Supporting Documentation and Analysis Exercises

| Case | Topic |
|---|---|
| 008 | Windows Persistence Detection |
| 009 | Phishing Email Investigation |
| 010 | Security Incident Investigation |
| 011 | Alert Triage and Escalation |
| 012 | Incident Ticket Documentation |
| 013 | MITRE ATT&CK Mapping |
| 014 | False Positive Analysis |
| 015 | IOC Analysis Concepts |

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
