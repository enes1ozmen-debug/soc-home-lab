# Case 007 — Suspicious Process Investigation

## Objective

Investigate Windows process creation events and analyze process behavior, parent-child relationships, execution paths, and command-line arguments.

## Environment

- Operating System: Windows 11
- Monitoring Tool: Microsoft Sysmon
- Log Source: Sysmon Operational
- Event ID: 1 — Process Creation

## Investigation Methodology

1. Reviewed running processes using PowerShell.
2. Examined process IDs and parent process IDs.
3. Reviewed Sysmon Event ID 1 records.
4. Analyzed executable paths, parent processes, command lines, and user accounts.
5. Compared observed activity with expected application behavior.

## Observed Process

| Field | Observed Value |
|---|---|
| Image | `C:\Program Files\Splunk\bin\splunk-optimize.exe` |
| ParentImage | `C:\Program Files\Splunk\bin\splunkd.exe` |
| User | `NT SERVICE\Splunkd` |
| Event ID | 1 |
| Application | Splunk Enterprise |

## Command Line Analysis

The observed command line included:

- `splunk-optimize`
- A Splunk metrics index directory
- `--log-to-splunkd-log`

These arguments are consistent with Splunk index optimization activity.

## Findings

The process was executed from the Splunk installation directory.

The parent process was `splunkd.exe`, and the execution account was `NT SERVICE\Splunkd`.

The observed process hierarchy and command-line arguments are consistent with expected Splunk maintenance activity.

## Analyst Conclusion

No evidence of malicious activity was identified in the examined process creation event.

The observed activity appears consistent with legitimate Splunk operations. This conclusion is limited to the event analyzed and does not establish that the entire system is free of threats.

## Skills Practiced

- Windows Process Analysis
- Sysmon Event ID 1 Investigation
- Parent-Child Process Analysis
- Command-Line Analysis
- Process Attribution
- Security Event Documentation

## Disclaimer

This investigation was conducted in a controlled personal lab environment for educational purposes.
