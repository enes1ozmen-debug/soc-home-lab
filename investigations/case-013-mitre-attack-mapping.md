# Case 013 — MITRE ATT&CK Mapping

## Objective
Map observed security activities to the MITRE ATT&CK framework.

## Framework
MITRE ATT&CK Enterprise

## Technique Mapping

| Observed Activity | Technique ID | Technique Name |
|---|---|---|
| Multiple failed logon attempts | T1110 | Brute Force |
| Process execution monitoring | T1059 | Command and Scripting Interpreter |
| Suspicious process investigation | T1057 | Process Discovery |

## Investigation Context

### 1. Failed Logon Attempts
Windows Security Event ID 4625 was reviewed to identify failed authentication attempts.

**Potential mapping:** T1110 — Brute Force.

Note: Failed logons alone do not confirm a brute-force attack.

### 2. Process Execution
Sysmon Event ID 1 was used to examine process creation activity.

**Potential mapping:** T1059 — Command and Scripting Interpreter.

Note: Process creation alone does not establish malicious script execution.

### 3. Process Investigation
Process names, parent processes, executable paths, and command lines were reviewed.

**Potential mapping:** T1057 — Process Discovery.

Note: The observed Splunk optimization process was assessed as legitimate. This technique mapping is a detection reference, not a claim that the process performed malicious discovery.

## Analyst Assessment
MITRE ATT&CK mapping helps analysts describe observed behaviors using a common framework.

Mappings must be supported by evidence and should not be treated as proof of an attack.

## Conclusion
This exercise demonstrates basic MITRE ATT&CK knowledge and the ability to connect endpoint and authentication telemetry with relevant adversary techniques.

## Disclaimer
Educational lab documentation based on controlled personal lab observations.
