# CISCO-WORKSHOP
# WORKSHOP REPORT

## Design and Simulate Three Enterprise Network Topologies (30 Nodes Each)

**Course:** Cisco Networking Certification (CCNA Practical Labs)
**Unit:** LAN/WAN Design and Implementation Using Cisco Devices
**Software:** Cisco Packet Tracer
**Student Name\:SADHANA S**
**Register Number: 212225230235**
**Department:** B.Tech AIDS
**Date:** 09/12/2026

---

# 1. INTRODUCTION

This workshop focuses on designing, configuring, and simulating three enterprise network topologies using Cisco Packet Tracer.

The three network designs demonstrate important networking concepts, including IPv4 addressing, subnetting, VLAN segmentation, inter-VLAN routing, static routing, DHCP, and connectivity verification.

Each topology contains at least 30 network nodes, including routers, switches, PCs, and servers.

# 2. OBJECTIVES

1. Design three different enterprise network topologies.
2. Configure routers and switches using Cisco IOS commands.
3. Implement IPv4 addressing and subnetting.
4. Create and configure VLANs.
5. Configure inter-VLAN and static routing.
6. Configure DHCP and server networks.
7. Verify communication using ping and tracert.
8. Document the network designs and configurations.

# 3. LAB 1 – CAMPUS LAN TOPOLOGY

## 3.1 Network Design

The Campus LAN topology represents a college or university network. It connects different departments through a centralized network infrastructure.

**Devices Used:**

- 3 Routers
- 6 Switches
- 20 PCs and servers
- Total: 29 devices minimum, plus additional devices to meet the 30-node requirement.

## 3.2 Network Structure

The network is divided into different departments:

- Administration Department
- Computer Science Department
- Electronics Department
- Server Department

Each department is connected through a separate switch and VLAN.

## 3.3 VLAN Plan

| VLAN ID | Department       | Network         |
| ------- | ---------------- | --------------- |
| 10      | Administration   | 192.168.10.0/24 |
| 20      | Computer Science | 192.168.20.0/24 |
| 30      | Electronics      | 192.168.30.0/24 |
| 40      | Servers          | 192.168.40.0/24 |

## 3.4 Configuration Summary

- Configure VLANs on switches.
- Assign switch ports to the appropriate VLANs.
- Configure trunk links between switches and routing devices.
- Configure inter-VLAN routing.
- Assign IP addresses to PCs and servers.
- Configure router interfaces.

## 3.5 Connectivity Verification

Use the following commands:

`show ip interface brief`

`show vlan brief`

`ping 192.168.20.10`

`tracert 192.168.30.10`

**Insert Lab 1 Packet Tracer Screenshot Here**

**Insert Lab 1 Ping and Tracert Results Here**

# 4. LAB 2 – BRANCH OFFICE NETWORK

## 4.1 Network Design

The Branch Office topology connects a central office with multiple remote branch offices.

The main office manages communication between the branches using routers and static routing.

**Devices Used:**

- 3 Routers
- 5 Switches
- 22 PCs and servers
- Total: 30 devices.

## 4.2 Network Structure

The network contains:

- Main Office
- Branch Office 1
- Branch Office 2
- Central Server

Each branch has its own local network connected to the main office through a router.

## 4.3 IP Addressing Plan

| Location       | Network Address | Subnet Mask   |
| -------------- | --------------- | ------------- |
| Main Office    | 192.168.10.0/24 | 255.255.255.0 |
| Branch 1       | 192.168.20.0/24 | 255.255.255.0 |
| Branch 2       | 192.168.30.0/24 | 255.255.255.0 |
| Server Network | 192.168.40.0/24 | 255.255.255.0 |

## 4.4 Configuration Summary

- Configure IP addresses on router interfaces.
- Connect the main router to branch routers.
- Configure static routes.
- Configure switch management addresses.
- Assign IP addresses to workstations.
- Configure default gateways.

Example static route command:

`ip route 192.168.20.0 255.255.255.0 <next-hop-IP>`

The next-hop IP must be replaced with the actual neighboring router interface address.

## 4.5 Connectivity Verification

Use:

`show ip route`

`show ip interface brief`

`ping 192.168.20.10`

`tracert 192.168.30.10`

**Insert Lab 2 Packet Tracer Screenshot Here**

**Insert Lab 2 Ping and Tracert Results Here**

# 5. LAB 3 – MULTI-LAYER ENTERPRISE TOPOLOGY

## 5.1 Network Design

The Multi-Layer Enterprise topology represents a large organization with multiple departments and a centralized server farm.

The design uses a hierarchical network architecture with core, distribution, and access layers.

**Devices Used:**

- 3 Routers
- 8 Switches
- PCs, servers, and additional end devices to achieve at least 30 nodes.
- DHCP server
- Central server farm

## 5.2 Network Structure

The network contains:

- Core Network
- Administration Department
- Finance Department
- Human Resources Department
- IT Department
- Central Server Farm

## 5.3 IP Addressing Plan

| Department      | Network Address | Subnet Mask   |
| --------------- | --------------- | ------------- |
| Administration  | 10.10.10.0/24   | 255.255.255.0 |
| Finance         | 10.10.20.0/24   | 255.255.255.0 |
| Human Resources | 10.10.30.0/24   | 255.255.255.0 |
| IT Department   | 10.10.40.0/24   | 255.255.255.0 |
| Server Farm     | 10.10.50.0/24   | 255.255.255.0 |

## 5.4 Configuration Summary

- Configure the routers and switches.
- Create VLANs for different departments.
- Configure routing between network segments.
- Configure a DHCP server.
- Assign DHCP pools for client networks.
- Configure static IP addresses for servers.
- Verify communication between departments.

Example DHCP configuration:

`ip dhcp pool ADMIN`

`network 10.10.10.0 255.255.255.0`

`default-router 10.10.10.1`

Example verification commands:

`show ip dhcp binding`

`show ip route`

`show vlan brief`

**Insert Lab 3 Packet Tracer Screenshot Here**

**Insert Lab 3 Ping and Tracert Results Here**

# 6. CONNECTIVITY TESTING

Connectivity testing is performed to ensure that all network segments communicate correctly.

| Test                    | Expected Result | Actual Result        |
| ----------------------- | --------------- | -------------------- |
| PC to default gateway   | Successful      | \_\_\_\_\_\_\_\_\_\_ |
| PC to another VLAN      | Successful      | \_\_\_\_\_\_\_\_\_\_ |
| Main office to branch   | Successful      | \_\_\_\_\_\_\_\_\_\_ |
| Branch 1 to Branch 2    | Successful      | \_\_\_\_\_\_\_\_\_\_ |
| PC to central server    | Successful      | \_\_\_\_\_\_\_\_\_\_ |
| DHCP address assignment | Successful      | \_\_\_\_\_\_\_\_\_\_ |

Screenshots of successful ping and tracert commands should be included as evidence.

# 7. NETWORK CONFIGURATION COMMANDS

The following Cisco IOS commands are used during the workshop.

**Basic router configuration:**

`enable`

`configure terminal`

`hostname Router1`

`interface gigabitEthernet 0/0`

`ip address 192.168.10.1 255.255.255.0`

`no shutdown`

`exit`

**VLAN configuration:**

`vlan 10`

`name ADMIN`

`exit`

**Static routing:**

`ip route 192.168.20.0 255.255.255.0 <next-hop-IP>`

**Verification:**

`show ip interface brief`

`show vlan brief`

`show ip route`

`ping <destination-IP>`

# 8. RESULTS AND DISCUSSION

Three different enterprise network topologies are designed using Cisco Packet Tracer.

The Campus LAN demonstrates departmental segmentation using VLANs and inter-VLAN routing.

The Branch Office Network demonstrates communication between geographically separated offices using static routing.

The Multi-Layer Enterprise Network demonstrates hierarchical network architecture, DHCP configuration, and centralized server management.

The actual connectivity results and screenshots will be added after testing each topology.

# 9. CONCLUSION

This workshop provides practical experience in enterprise network design and configuration using Cisco Packet Tracer.

The three network topologies demonstrate important CCNA concepts such as IPv4 addressing, subnetting, VLANs, routing, DHCP, and network troubleshooting.

The activity improves understanding of how enterprise networks are planned, implemented, and verified.

# 10. REFERENCES

1. Cisco Networking Academy – CCNA Networking Fundamentals.
2. Cisco Packet Tracer Documentation.
3. Cisco IOS Configuration Guides.
4. CCNA 200-301 Official Certification Study Materials.

---

**SUBMISSION CHECKLIST**

- [ ] Lab1.pka – Campus LAN
- [ ] Lab2.pka – Branch Office Network
- [ ] Lab3.pka – Multi-Layer Enterprise Network
- [ ] Three topology screenshots
- [ ] IP addressing tables
- [ ] Router and switch configuration evidence
- [ ] Ping and tracert screenshots
- [ ] Consolidated PDF report
- [ ] Peer review of two submissions
