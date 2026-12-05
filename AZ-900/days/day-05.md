# AZ-900 Day 5: Azure Networking (VNet, Subnets, NSG, VPN, ExpressRoute & DNS)

## 1. Core Virtual Networking
- **Virtual Network (VNet):** Your private, isolated network in Azure divided into **Subnets** (e.g., `web-subnet`, `db-subnet`).
- **VNet Peering:** Connects two VNets directly over Microsoft's private fiber backbone (low latency, no public internet).
- **NSG (Network Security Group):** Stateful firewall filtering traffic in/out of Subnets or NICs by IP, Port, and Protocol.

## 2. Connecting On-Premises to Azure
- **VPN Gateway (Site-to-Site / Point-to-Site):** Encrypted tunnel over the **public internet** (lower cost, internet-dependent speed).
- **Azure ExpressRoute:** **Dedicated private fiber connection** between your datacenter and Azure (bypasses the public internet—higher reliability, low latency, higher cost).

## 3. Public Endpoints & Routing
- **Azure DNS:** Hosts your domain DNS records (`api.company.com`) on Azure's global name servers.
- **Public vs. Private Endpoints:** **Private Endpoint** gives a PaaS service (like Azure SQL or Key Vault) a private IP inside your VNet so traffic never touches the public internet!

## 4. Exam Check
**Q:** A bank requires a dedicated, private connection from its headquarters to Azure that never traverses the public internet. Which service should they choose?
<details><summary><strong>Answer</strong></summary><strong>Azure ExpressRoute</strong>.</details>
