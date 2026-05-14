# Technological Irbid (TechBid) Global Network Infrastructure

## 🌐 Project Overview
A comprehensive multi-national enterprise network design connecting a central HQ in **Irbid, Jordan** with international branches in **London, Dubai, and Riyadh**.

## 🚀 Key Features
* **Dynamic Routing:** OSPF Area 0 implementation for global reachability.
* **Network Segmentation:** Structured VLAN hierarchy (VLANs 10-60).
* **Inter-VLAN Routing:** Layer 3 switching handling HQ internal traffic.
* **Services:** Centralized Web (EcoBin Platform) and DNS services.

## 📊 Network Topology
![Topology](01_Full_Topology.png)

## 📋 Logical Design & Addressing
| Device | VLAN | IP Address | Subnet Mask | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| PC1 (IT) | 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Web Server | 20 | 192.168.20.50 | 255.255.255.0 | 192.168.20.1 |
| London PC | 60 | 192.168.60.10 | 255.255.255.0 | 192.168.60.1 |

## 🔍 Verification & Testing
### **1. OSPF Routing Table**
![Routing](03_OSPF_Routes.png)

### **2. Web Service Access (EcoBin)**
![Web Server](05_Web_Server_Test.png)

### **3. Connectivity Test (Ping Success)**
![Ping](06_Ping_Success.png)

## 📁 Project Contents
* `Technological-Irbid-Network.pkt`: The original Cisco Packet Tracer file.
* `TechBid.pdf`: Detailed technical report.
* `LICENSE`: MIT License (Copyright Protection).

---
*Created as part of the CCNA certification path.*
