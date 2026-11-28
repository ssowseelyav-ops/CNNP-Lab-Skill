# Skill 2 – Three-Point Packet Capture

## Objective
To capture and analyze network packets at three different points (Host1, Router, and Host2) to understand packet flow and network performance.

## Tools Used
- Ubuntu Linux
- Wireshark / Tshark
- Netcat
- Network Namespaces
- Traffic Control (TC)

## Experiment Overview
1. Install the required networking tools.
2. Create three network namespaces: Host1, Router, and Host2.
3. Configure IP addresses and routing.
4. Test connectivity using Ping.
5. Apply network delay and packet loss.
6. Capture packets at all three points.
7. Send and analyze TCP messages.
8. Compare TTL values across captures.

## Output Files
- `cap1.pcap` – Host1 packet capture
- `cap2.pcap` – Router packet capture
- `cap3.pcap` – Host2 packet capture

## Expected Outcome
Understand packet transmission through a router, analyze TTL values, and observe the effects of network delay and packet loss.

## Conclusion
Successfully studied packet flow and network traffic using three-point packet capture and Wireshark/Tshark.
