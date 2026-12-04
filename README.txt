# Inter-VLAN Routing and DHCP

## Project Overview

This project demonstrates Inter-VLAN Routing and DHCP using a Cisco Layer 3 switch in Cisco Packet Tracer.

The goal is to separate the network into multiple VLANs and allow devices in different VLANs to communicate through the Layer 3 switch. DHCP is used to assign IP addresses to client devices automatically.

## VLANs

| VLAN ID | VLAN Name |
|---:|---|
| 10 | IT |
| 20 | Security |
| 30 | HR |
| 40 | Finance |
| 50 | Management |

## Network Topology

Add a screenshot of your Packet Tracer topology to this repository and name it `Topology.png`.

![Network Topology](Topology.png)

## IP Addressing

The SVI addresses discussed for this project are:

| VLAN ID | SVI IP Address |
|---:|---|
| 10 | 192.168.10.254 |
| 20 | 192.168.20.254 |
| 30 | 192.168.30.254 |
| 40 | 192.168.40.254 |
| 50 | 192.168.50.254 |

Confirm these addresses against your final Packet Tracer configuration before publishing.

## Technologies and Features

- Cisco Packet Tracer
- Layer 3 switching
- VLAN segmentation
- IEEE 802.1Q trunking
- Switched Virtual Interfaces (SVIs)
- Inter-VLAN Routing
- DHCP

## Configuration

The Layer 3 switch provides routing between VLANs and DHCP services for client devices.

You can add your final switch CLI configuration as `Switch-Configuration.txt`.

## Verification and Testing

Document the following tests with screenshots if available:

1. Client devices receive IP addresses automatically through DHCP.
2. Each client receives an address from the correct VLAN subnet.
3. The default gateway matches the SVI address for its VLAN.
4. Devices in different VLANs can communicate successfully.

## Project Files

- `Inter-vlan-routing-dhcp.pkt` — Cisco Packet Tracer project file.
- `Topology.png` — Network topology screenshot (to be added).
- `Switch-Configuration.txt` — Final switch configuration (optional).
- `README.txt` — Project documentation.

## Notes

This documentation is based on the project details shared so far. Check the VLAN names, IP addressing, and final configuration against your Packet Tracer file before publishing.
