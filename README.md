# Calgary Enterprise Network Lab
**Platform:** Cisco Packet Tracer 8.x  
**Topology:** Multi-Floor Office Building (200-300 Users)  
**Date:** May 2026

## Overview
A production-grade three-tier hierarchical enterprise network built and 
verified in Cisco Packet Tracer. Designed to demonstrate enterprise 
networking skills relevant to Calgary employers across Oil & Gas, 
Telecom, MSP, and Enterprise IT sectors.

## Topology
- **Edge:** Cisco ASA 5505 Firewall with DMZ
- **Core:** 2x Cisco 3560-24PS (HSRP, OSPF, Inter-VLAN routing)
- **Distribution:** 6x Cisco 2960-24TT (3 floors, redundant uplinks)
- **Access:** 9x Cisco 2960-24TT (PortFast, BPDU Guard, Voice VLAN)
- **Server Farm:** AD, DHCP, Syslog, NTP servers

## VLAN Design
| VLAN | Name | Subnet |
|---|---|---|
| 10 | F1-Data | 10.10.10.0/24 |
| 11 | F1-Voice | 10.10.11.0/24 |
| 20 | F2-Data | 10.10.20.0/24 |
| 21 | F2-Voice | 10.10.21.0/24 |
| 30 | F3-Exec-Data | 10.10.30.0/24 |
| 31 | F3-Voice | 10.10.31.0/24 |
| 50 | Corp-Wireless | 10.10.50.0/23 |
| 60 | Guest-Wireless | 192.168.60.0/24 |
| 99 | Server-Farm | 10.10.99.0/24 |
| 100 | OOB-Management | 10.10.100.0/24 |

## Skills Demonstrated
- Three-tier hierarchical network design
- Dual redundant core switches with HSRP failover
- VLAN segmentation across 3 floors
- Inter-VLAN routing via Layer 3 SVIs
- RSTP with correct root bridge assignment
- Trunk configuration with allowed VLAN lists
- PortFast and BPDU Guard on access ports
- DHCP relay (ip helper-address)
- OOB management VLAN
- SSH-only management access
- Server farm design (AD, DHCP, Syslog, NTP)

## Verified Tests
| Test | Result |
|---|---|
| VLAN verification | PASS |
| STP root bridge | PASS |
| HSRP active/standby | PASS |
| Inter-VLAN routing | PASS |
| DHCP relay | PASS |
| PortFast on access ports | PASS |
| Management VLAN reachability | PASS |
| Distribution switch reachability | PASS |

## Files
- `Calgary-Enterprise-Network-v1.pkt` — Packet Tracer project file
- `configs/` — Running configurations for all 11 devices
- `screenshots/` — CLI verification outputs for all tests

## IP Scheme
- Core SW-01 SVIs: 10.10.x.1
- Core SW-02 SVIs: 10.10.x.2
- HSRP Virtual IPs: 10.10.x.254
- AD/DNS: 10.10.99.10
- DHCP: 10.10.99.12
- NTP: 10.10.99.13
- Syslog: 10.10.99.20