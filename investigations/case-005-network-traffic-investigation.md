# Case 005 — Network Traffic Investigation

## Objective
Analyze network traffic using Wireshark to understand network communication and identify potentially suspicious activity.

## Environment
- Operating System: Windows 11
- Network Analysis Tool: Wireshark
- Analysis Type: Network Traffic Analysis

## Investigation Goals
- Inspect captured network packets.
- Identify DNS queries and responses.
- Examine TCP communication.
- Understand source and destination addresses.
- Apply Wireshark display filters.

## Analysis Methodology
1. Capture network traffic in a controlled environment.
2. Apply relevant display filters.
3. Identify important network protocols.
4. Review packet details.
5. Document observations and findings.

## Findings
To be completed after the practical investigation.

## Analyst Conclusion
The investigation will document network traffic observations and distinguish normal communication from potentially suspicious behavior.

## Skills Practiced
- Wireshark
- Packet Analysis
- DNS Analysis
- TCP/IP Fundamentals
- Network Traffic Investigation

## Disclaimer
All analysis will be conducted in a controlled personal lab environment for educational purposes.

## Findings

### DNS Traffic Analysis

- Total captured packets: 10,637
- DNS packets displayed: 113
- Local IP address: 192.168.1.4
- DNS server: 8.8.8.8
- Protocol: DNS

### Observed DNS Traffic

DNS queries and responses were observed involving domains associated with Microsoft, Google, Baidu, and Microsoft Office services.

A DNS response containing "No such name" was also observed for a localhost-related query.

### Analyst Conclusion

DNS traffic was successfully captured and filtered using Wireshark.

The observed traffic demonstrates normal DNS query and response behavior. No malicious activity was confirmed from this capture alone.

## Skills Practiced
- Wireshark Packet Capture
- DNS Traffic Analysis
- Display Filters
- Source and Destination IP Identification
- Network Protocol Analysis
