# Azure-Virtual-Network-with-Subnet-Level-NSG-Configuration

Secure and segment your workloads by attaching **Network Security Groups (NSGs)** to **subnets** in an Azure Virtual Network (VNet).  
This project creates a VNet with two subnets—**AppSubnet** and **DBSubnet**—and enforces **least-privilege access** using NSG rules, then validates connectivity with Virtual Machines.

---

## 📌 Goals

- Build a VNet with multiple subnets.
- Apply NSGs at the **subnet level** (not NIC level) to control inbound/outbound traffic.
- Allow only required flows (e.g., HTTP/SSH to App tier, SQL from App to DB).
- Validate rules using simple VM connectivity tests.
- Provide IaC and CLI steps, plus deployment and cleanup guidance.

---

## 🧰 Services & Tech

- **Azure Virtual Network (VNet)**
- **Subnets**: `AppSubnet`, `DBSubnet`
- **Network Security Groups (NSG)**
- **Azure Virtual Machines (Linux)**
- **Azure CLI** (or PowerShell)
- **Optional**: ARM/Bicep/Terraform (IaC)

---

## 🗂️ Repository Structure

```text
📦 azure-nsg-subnet-project
 ┣ 📂 docs
 ┃ ┣ architecture.png
 ┃ ┗ setup-guide.md
 ┣ 📂 scripts
 ┃ ┗ deploy.sh
 ┣ azure-nsg-subnet.json        # Optional ARM template (future)
 ┣ LICENSE
 ┗ README.md
``



