# CCNA-Lab-02-VLANs
Cisco CCNA lab demonstrating VLAN creation, port assignment, and network segmentation.

## Overview

This lab demonstrates how to configure Virtual Local Area Networks (VLANs) on a Cisco switch. The network is divided into two departments, Sales and IT, to improve network organization, security, and traffic management.

---

##  Objectives

- Create VLAN 10 and VLAN 20
- Assign switch ports to the correct VLAN
- Verify VLAN membership
- Test communication within the same VLAN
- Demonstrate network segmentation

---

##  Devices Used

| Device | Quantity |
|---------|---------:|
| Cisco 2960 Switch | 1 |
| PC | 4 |

---

##  VLAN Configuration

| VLAN ID | Name | Assigned Ports |
|---------|------|----------------|
| 10 | SALES | Fa0/1, Fa0/2 |
| 20 | IT | Fa0/3, Fa0/4 |

---

##  IP Addressing

| Device | VLAN | IP Address |
|---------|------|------------|
| PC1 | 10 | 192.168.10.10/24 |
| PC2 | 10 | 192.168.10.11/24 |
| PC3 | 20 | 192.168.20.10/24 |
| PC4 | 20 | 192.168.20.11/24 |

> **Note:** No default gateway is configured because inter-VLAN routing is not implemented in this lab.

---

##  Configuration

- Create VLAN 10 (SALES)
- Create VLAN 20 (IT)
- Configure access ports
- Assign ports to their respective VLANs
- Save the running configuration

---

##  Verification

- Verify VLANs using `show vlan brief`
- Confirm PC1 can communicate with PC2
- Confirm PC3 can communicate with PC4
- Confirm communication between VLAN 10 and VLAN 20 is **not** possible

---

##  Technologies

- Cisco IOS
- VLANs
- Access Ports
- Cisco Packet Tracer

---

##  Skills Gained

- VLAN creation
- VLAN management
- Access port configuration
- Layer 2 network segmentation
- Basic switch administration
- Network verification

---



##  Outcome

The network was successfully segmented into two separate VLANs. Devices within the same VLAN communicated successfully, while communication between different VLANs was blocked, demonstrating proper Layer 2 network segmentation.
