# Case 007 — Suspicious Process Investigation

## Objective

Investigate Windows processes to understand their execution behavior and identify potentially suspicious activity.

## Environment

- Operating System: Windows 11
- Monitoring Tool: Microsoft Sysmon
- Log Source: Sysmon Operational Event Log
- Event ID: 1 — Process Creation

## Investigation Methodology

1. Review process creation events in Sysmon.
2. Examine process names and executable paths.
3. Identify parent-child process relationships.
4. Review command-line arguments.
5. Compare observed behavior with expected system activity.
6. Document unusual findings for further investigation.

## Key Fields Analyzed

| Field | Description |
|---|---|
| Image | Executable file path |
| ParentImage | Parent process path |
| CommandLine | Process execution command |
| User | Account that started the process |
| ProcessId | Process identifier |
| ParentProcessId | Parent process identifier |

## Findings

Investigation results will be added after reviewing actual Sysmon process creation events.

## Analyst Conclusion

A process should not be classified as malicious based only on its name or execution path.

Process behavior, parent-child relationships, command-line arguments, and surrounding activity should be considered before determining whether further investigation is required.

## Skills Practiced

- Windows Process Analysis
- Sysmon Event ID 1 Investigation
- Parent-Child Process Analysis
- Command-Line Analysis
- Security Event Documentation

## MITRE ATT&CK

- T1059 — Command and Scripting Interpreter (potentially relevant depending on observed activity)

## Disclaimer

This investigation is conducted in a controlled personal lab environment for educational purposes.
