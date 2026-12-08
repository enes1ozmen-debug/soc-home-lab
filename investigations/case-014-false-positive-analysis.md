# Case 014 — False Positive Analysis

## Objective
Understand how SOC analysts identify and evaluate potential false positive security alerts.

## Environment
- Operating System: Windows 11
- SIEM: Splunk Enterprise
- Monitoring: Microsoft Sysmon
- Log Source: Windows Security and Sysmon logs

## Scenario
A process creation event generated an investigation alert during routine system monitoring.

The observed process was:

- Process: splunk-optimize.exe
- Parent Process: splunkd.exe
- User: NT SERVICE\Splunkd

## Investigation

The following attributes were reviewed:

1. Process executable path
2. Parent process
3. Command-line arguments
4. Executing user account
5. Application context

## Findings

The process was located inside the Splunk installation directory.

The parent process was splunkd.exe, and the executing account was NT SERVICE\Splunkd.

The command line contained arguments related to Splunk index optimization.

These attributes were consistent with normal Splunk Enterprise maintenance activity.

## Analyst Assessment

**Classification:** Likely legitimate activity

**False Positive Assessment:** The observed process should not be treated as malicious based on the available evidence.

**Confidence:** Moderate

Additional context would be required before making a definitive security determination.

## Recommended Actions
- Document the observed process attributes.
- Verify the process against expected application behavior.
- Monitor for unusual changes in execution context.
- Avoid blocking legitimate system processes without sufficient evidence.

## Conclusion
This investigation demonstrates how process context and behavioral evidence can help SOC analysts distinguish legitimate activity from potentially malicious behavior.

## Disclaimer
This is an educational lab investigation based on a previously observed process in a controlled Windows 11 environment.
