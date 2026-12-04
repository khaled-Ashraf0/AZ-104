# ☁️ Azure Enterprise Networking & Security Infrastructure Lab

A comprehensive, production-grade Azure environment implementation focusing on enterprise network architecture, perimeter security, high availability, and isolated private connectivity.

---

## 📐 Architecture Diagram

![Azure Secure Enterprise Network Topology](./azure-network-topology.svg)

---

## 🛠️ Implemented Concepts & Architecture Features

### 1. Hub-and-Spoke Topology & Peering
* Configured primary Hub VNet and Spoke VNets with bi-directional **VNet Peering**.
* Enabled transit routing and centralized network controls.

### 2. Perimeter Security & Ingress Control
* **Azure Firewall:** Centralized inspection for inbound, outbound, and east-west traffic.
* **Application Gateway (WAF):** Layer-7 web traffic load balancing and web application protection.
* **Azure Bastion:** Secure, agentless RDP/SSH administration without assigning public IPs to VMs.

### 3. Workload Protection & High Availability
* Applied **Network Security Groups (NSGs)** & **Application Security Groups (ASGs)** for granular micro-segmentation.
* Configured **Internal Load Balancer (L4)** for database and application tier redundancy.

### 4. Isolated Private Connectivity
* Integrated **Private Endpoints** for secure PaaS and Storage communication.
* Implemented **Azure Private DNS Zones** for automatic internal name resolution.

---

## 📸 Lab Deployment Screenshots & Evidence

<details>
<summary><b>🔍 Click here to view all deployment screenshots</b></summary>

<br>

<img width="1918" height="1078" alt="Lab Step" src="https://github.com/user-attachments/assets/33d89de3-e7d2-423e-83f7-6ff2d5fcc7d4" />
<img width="1918" height="1078" alt="Lab Step" src="https://github.com/user-attachments/assets/e5a72062-aa99-4963-b100-89a6159a79ed" />
<img width="1918" height="1078" alt="Lab Step" src="https://github.com/user-attachments/assets/7c749fbc-596d-40aa-9538-3173afa5fed3" />
<img width="1918" height="1078" alt="Lab Step" src="https://github.com/user-attachments/assets/02344fbf-0cf1-4c18-962f-d9c9c0989895" />
<img width="1911" height="1078" alt="Lab Step" src="https://github.com/user-attachments/assets/472ec0c3-37d8-4f57-bc8a-97dc53c25971" />
<img width="1918" height="1078" alt="Lab Step" src="https://github.com/user-attachments/assets/f94c7122-701d-4d03-91ba-7a4fa95e2006" />
<img width="1918" height="1031" alt="Lab Step" src="https://github.com/user-attachments/assets/5da00289-a89d-4f67-9026-f426be329170" />
<img width="1918" height="1078" alt="Lab Step" src="https://github.com/user-attachments/assets/40968f13-7621-4bc5-981a-7a419c89e7ae" />
<img width="1918" height="1030" alt="Lab Step" src="https://github.com/user-attachments/assets/5da9168b-848b-4b3a-b4a7-15d47f2d5319" />
<img width="1917" height="1025" alt="Lab Step" src="https://github.com/user-attachments/assets/7be1e6ff-a64e-46ec-837b-ec74f833b6e0" />
<img width="1918" height="1036" alt="Lab Step" src="https://github.com/user-attachments/assets/29f2364f-0f4b-4a9f-a000-d939181762ae" />
<img width="1918" height="1078" alt="Lab Step" src="https://github.com/user-attachments/assets/cdbccb0-3ef6-4703-834d-728151f18c4e" />
<img width="1918" height="897"  alt="Lab Step" src="https://github.com/user-attachments/assets/450ae387-2aaf-4a36-b635-09440b48f86f" />
<img width="1918" height="1036" alt="Lab Step" src="https://github.com/user-attachments/assets/9b01940e-db6a-4a29-81fc-07a02e99adc" />

</details>

---

🔗 **Interactive Portfolio:** [khaled-ashraf0.github.io/portfolio](https://khaled-ashraf0.github.io/portfolio/)













