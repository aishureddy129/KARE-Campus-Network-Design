# KARE Campus Network Design Using VLAN and Network Services

**A Campus Network Simulation Project using Cisco Packet Tracer**

## 1. Project Overview

This project presents the design and simulation of a structured campus network based on the campus layout of Kalasalingam Academy of Research and Education (KARE), Krishnankoil, Tamil Nadu.

The network uses VLANs to separate departments, Inter-VLAN Routing for communication between departments, and centralized network services such as DHCP, DNS, and Web services.

## 2. Problem Statement

A large campus requires reliable communication between multiple academic blocks, hostels, the library, and administrative sections. A properly structured network is needed to improve communication, manage network traffic, and provide centralized services.

## 3. Objectives

- Design a hierarchical campus network topology.
- Create separate VLANs for different departments and facilities.
- Configure Inter-VLAN Routing.
- Provide automatic IP address allocation using DHCP.
- Configure DNS and Web services.
- Test connectivity between different VLANs and servers.

## 4. Technologies Used

- Cisco Packet Tracer
- Cisco 3650-24PS Layer 3 Switch
- Cisco 2911 Router
- VLAN Configuration
- Inter-VLAN Routing
- DHCP
- DNS
- HTTP Web Server

## 5. Network Architecture

The project follows an **Extended Star (Hierarchical Star) Topology**.

The central Layer 3 switch connects the campus access switches and provides routing between VLANs. A router connects the campus network to the external network representation.

The simulated campus includes academic blocks, library, research block, hostels, admission block, COE block, and a centralized server room.

## 6. VLAN and IP Addressing

| VLAN ID | Department / Facility | Network |
|---|---|---|
| 20 | Computer | 192.168.20.0/24 |
| 30 | CSE & ECE | 192.168.30.0/24 |
| 40 | Engineering | 192.168.40.0/24 |
| 50 | Civil | 192.168.50.0/24 |
| 60 | Mechanical | 192.168.60.0/24 |
| 70 | Biomedical | 192.168.70.0/24 |
| 80 | Library | 192.168.80.0/24 |
| 90 | Research | 192.168.90.0/24 |
| 100 | Boys Hostel | 192.168.100.0/24 |
| 110 | Girls Hostel | 192.168.110.0/24 |
| 140 | Server Room | 192.168.140.0/24 |

Each VLAN uses its corresponding `.1` address as the default gateway.

## 7. Centralized Server Configuration

| Service | IP Address |
|---|---|
| DHCP Server | 192.168.140.2 |
| DNS Server | 192.168.140.3 |
| Web Server | 192.168.140.4 |
| Email Server | 192.168.140.5 |

### DNS Records

- dns.klu.edu → 192.168.140.3
- mail.klu.edu → 192.168.140.5
- www.klu.edu → 192.168.140.4

## 8. Network Testing and Results

The following connectivity tests were performed successfully:

- Ping to the VLAN default gateway: `192.168.30.1`
- Ping to the Web Server: `192.168.140.4`
- DNS name resolution and connectivity: `www.klu.edu`
- Web access using `http://www.klu.edu`

**Result:** The final connectivity test achieved 4 packets sent, 4 received, and 0% packet loss.

The web browser successfully displayed the message:

**Welcome to KLU Campus Network.**

## 9. Project Screenshots

The `Screenshots` folder contains the network topology and project demonstration screenshots.

![Campus Network Topology](Screenshots/cn%20project%20topology.png)

## 10. Project Files

- [Cisco Packet Tracer Simulation](KARE-Campus-Network-Design/KARE_Campus_Network.pkt)
- [Project Report](KARE-Campus-Network-Design/Project%20Report.docx)
- [Project Screenshots](Screenshots/)
- ## 11. Project Demonstration Video

[Watch the KARE Campus Network Demonstration](https://drive.google.com/file/d/1JRkEmBYfl6YxQURxp5wBwBrGJMI76vCn/view?usp=sharing)

## 11. Team Members

- P. Aishwarya – 99240040304
- Y. Jaya Chithra – 99240040270
- P. Manasa – 99240040311
- N. Naga Bhavani – 99240040296

## 12. Conclusion

This project demonstrates a structured campus network design using VLANs, Inter-VLAN Routing, DHCP, DNS, and Web services in Cisco Packet Tracer.

It provides a practical understanding of campus network architecture, department-wise network segmentation, centralized services, and connectivity verification.

## Future Scope

- Implement network security and access control.
- Add wireless network management.
- Improve network monitoring.
- Extend the design with additional campus facilities.

---

**Project Domain:** Computer Networks  
**Institution:** Kalasalingam Academy of Research and Education (KARE)  
**Tool:** Cisco Packet Tracer
