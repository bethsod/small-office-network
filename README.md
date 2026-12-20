# Small Office Network Infrastructure

## Project Overview
A small office network infrastructure designed and simulated using Cisco Packet Tracer.

The network separates two departments into different VLANs and enables communication between them through inter-VLAN routing.

## Network Topology
See `network-topology.png`.

## Network Devices
- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 2 PCs

## Network Configuration

| Department | VLAN | IP Address | Default Gateway |
|---|---:|---|---|
| Accounting | 10 | 192.168.10.10 | 192.168.10.1 |
| Human Resources | 20 | 192.168.20.20 | 192.168.20.1 |

Subnet Mask: `255.255.255.0`

## Technologies
- VLAN Configuration
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Static IP Addressing
- Inter-VLAN Routing

## Testing
- Router connectivity verified.
- Inter-VLAN connectivity verified.
- Ping tests successful.

## Tools
- Cisco Packet Tracer

## Project Status
Initial network infrastructure completed.
