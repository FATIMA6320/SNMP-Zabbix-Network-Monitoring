                      Network Architecture

1. Overview

This project uses GNS3 to simulate a small network monitored by Zabbix through SNMPv2c.

2. Network Components

| Device | Role | IP Address |
|---|---|---|
| Cisco R1 - Fa0/0 | LAN Gateway | 192.168.10.1 |
| Cisco R1 - Fa0/1 | Management connection | 192.168.56.110 |
| PC1 | Virtual PC | 192.168.10.20 |
| PC2 | Virtual PC | 192.168.10.21 |
| PC3 | Virtual PC | 192.168.10.22 |
| Ubuntu admin01 | Zabbix Server | 192.168.56.105 |

3. Monitoring Architecture

Zabbix communicates with Cisco R1 using SNMPv2c over UDP port 161.

The Cisco router provides interface information, including incoming and outgoing traffic counters.

Zabbix collects and displays this information through monitoring dashboards and graphs.

4. Monitoring Flow

1. Cisco R1 exposes SNMP information.
2. Zabbix Server sends SNMP requests.
3. Cisco R1 responds with interface statistics.
4. Zabbix stores and visualizes the collected data.

5. Network Protocols
 
- Ethernet
- IPv4
- ICMP
- SNMPv2c
- UDP port 161

6. Project Status

Basic SNMP communication and network traffic monitoring are operational.