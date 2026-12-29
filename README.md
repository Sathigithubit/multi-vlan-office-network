# Multi-VLAN Office Network

A small office network in Cisco Packet Tracer that puts each department in its own VLAN, with inter-VLAN routing and automatic IP addressing.

## Summary
HR, Sales and IT are separated into VLANs across two switches. An 802.1Q trunk carries all VLANs to one router, which routes between them (router-on-a-stick) and hands out addresses by DHCP. Connectivity is checked with ping and traceroute.

## Topology
![Topology](images/topology.png)

## Traffic flow
![Inter-VLAN flow](images/inter-vlan-flow.png)
(https://ipcisco.com/wp-content/uploads/VLAN/Router-On-Stick-ipcisco.jpg)

## Addressing
| VLAN | Name | Subnet | Gateway | Switch ports |
|---|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 | Fa0/1-5 |
| 20 | Sales | 192.168.20.0/24 | 192.168.20.1 | Fa0/6-10 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | Fa0/11-15 |
| 99 | Management (native) | 192.168.99.0/24 | 192.168.99.1 | trunks |

## Build it
1. Add one 2911 router, two 2960 switches and six PCs.
2. Cable R1 G0/0 to SW1 G0/1, and SW1 G0/2 to SW2 G0/1.
3. On each switch, connect the PCs to Fa0/1 (HR), Fa0/6 (Sales) and Fa0/11 (IT).
4. Paste each file from `configs/` into that device's CLI.
5. Set every PC to DHCP.

## Verify
| Check | Command | Expected result |
|---|---|---|
| VLANs and ports | `show vlan brief` (switch) | VLANs 10, 20, 30, 99 listed |
| Trunks | `show interfaces trunk` (switch) | Native VLAN 99, allowed 10,20,30,99 |
| Sub-interfaces | `show ip interface brief` (R1) | All up/up |
| DHCP leases | `show ip dhcp binding` (R1) | One lease per PC |
| Reachability | `ping <other PC IP>` (PC) | Replies (first may time out) |
| Path | `tracert <other-VLAN PC IP>` (PC) | First hop is the VLAN gateway |

## Limitations and next steps
VLANs separate broadcast domains, but the router still lets departments reach each other. ACLs would be the next step to restrict that traffic. Port security and SSH management could also be added.

## Author
Ommi Satish

## License
MIT
