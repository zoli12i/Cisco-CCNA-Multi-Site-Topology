# Cisco-CCNA-Multi-Site-Topology
Cisco Packet Tracer simulation of a multi-site enterprise network, featuring a WAN backbone, two hotel locations, Home Office (HO) connectivity, and an IT operations headquarters.

# Enterprise Network Design & Simulation (Cisco Packet Tracer)

## 📌 Project Overview
This project is a comprehensive network simulation built in **Cisco Packet Tracer**. It demonstrates the design, configuration, and implementation of a multi-site enterprise infrastructure. The topology connects an IT Operations Headquarters, a 2-site Hotel Group, remote Home Office (HO) users, and a central WAN/ISP backbone.

This repository serves as a practical demonstration of my **CCNA-level networking skills**, focusing on routing, switching, security, and enterprise network architecture.

## 🗺️ Network Topology
<img width="1035" height="463" alt="image" src="https://github.com/user-attachments/assets/f788461b-704b-4353-829b-9d6526e21c8d" />
<img width="945" height="502" alt="image" src="https://github.com/user-attachments/assets/5207e184-c722-43c5-a222-28dab8a274c0" />
<img width="945" height="589" alt="image" src="https://github.com/user-attachments/assets/e84f54c8-9381-472e-a95d-3aad82a64754" />
<img width="945" height="578" alt="image" src="https://github.com/user-attachments/assets/e7ec3d8c-df9c-451f-874e-31e757016c07" />
<img width="712" height="528" alt="image" src="https://github.com/user-attachments/assets/ce5b43e3-de07-4d48-829e-5bc7a980719d" />


## 🏢 Architecture & Sites
The network is divided into several logical and physical locations:
* **IT Operations HQ (HQ1 & HQ2):** The central management hub containing corporate servers and end-user devices.
* **Hotel Group (e.g., Vienna site):** Hospitality network separated into guest and administration VLANs.
* **Remote Branches / HO:** Home Office connectivity representing remote workers accessing the corporate network.
* **WAN / ISP Backbone:** The core infrastructure connecting all remote sites using dynamic routing.

## ⚙️ Key Technologies & Configurations
This project features several advanced network configurations based on industry best practices:

* **Dynamic Routing (OSPFv2):** * Implemented Single-Area OSPF (Area 0, Process ID 1) across the WAN backbone.
  * Verified neighbor adjacencies, interface costs, and correct Hello/Dead timers.
* **Network Security & Optimization:**
  * Configured **OSPF Passive Interfaces** (`passive-interface default`) on all user-facing LAN ports (FastEthernet/GigabitEthernet) across all edge routers (HQ, Hotels, HO). This secures the routing domain by preventing OSPF packets from leaking to end-users.
* **LAN Switching & VLANs:**
  * Implemented Inter-VLAN routing to separate corporate, guest, and management traffic.
* **Network Address Translation (NAT):**
  * Configured internal to external traffic translation allowing local sites to reach the outside network.
* **Default Routing:**
  * Implemented default routes pointing towards the ISP and injected them into the OSPF domain.

## 🛠️ How to explore this project
1. **Packet Tracer File:** Download the `.pkt` file and open it in Cisco Packet Tracer to interact with the live simulation.
2. **Project Documentation:** Read the attached `.pdf` file for detailed planning and IP addressing schemes.
3. **Router Configurations:** Check the uploaded `.txt` files to review the exact CLI commands running on the main routers (e.g., HQ1_Edge_Router.txt).

---
*Created by Zoltán Simon - Junior IT Operations Technician*
