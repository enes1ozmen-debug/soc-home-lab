
# Case 002 — Failed Logon Investigation

## Objective
Investigate a failed Windows logon event using Windows Security Logs.

## Environment
- Operating System: Windows 11
- Log Source: Windows Security
- Event ID: 4625

## Event Details
- Account Name: senee
- Account Domain: ENES
- Failure Reason: Unknown user name or bad password
- Logon Type: 2 (Interactive)
- Source Network Address: ::1

## Analysis
The event records a failed interactive logon attempt.

The source address ::1 indicates that the authentication attempt originated from the local machine.

The failure reason indicates that the supplied username or password was incorrect.

## Findings
The failed logon was successfully recorded in Windows Security Logs.

The activity was generated during a controlled laboratory test.

## Analyst Conclusion
This event demonstrates how Windows records failed local logon attempts.

A single Event ID 4625 does not establish malicious activity.

## Skills Practiced
- Windows Security Log Analysis
- Event ID 4625 Investigation
- Logon Type Identification
- Basic Authentication Analysis
