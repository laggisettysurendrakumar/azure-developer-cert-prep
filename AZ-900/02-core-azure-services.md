# AZ-900 Module 2: Core Azure Services (Compute, Storage, Networking, Databases)

## 1. Resource Hierarchy (How Azure Organizes Everything)
`Management Groups` → `Subscriptions` (billing boundary) → `Resource Groups` (logical folder for an app's resources) → `Resources` (VMs, Databases, Storage).

## 2. Compute Services (Where Code Runs)
- **Azure Virtual Machines (IaaS):** Full control over Windows/Linux OS. Best for legacy apps or custom OS software.
- **Azure App Service (PaaS):** Managed web hosting for APIs and web apps with built-in auto-scaling and deployment slots.
- **Azure Functions (Serverless):** Runs small event-driven code snippets; scales to zero when idle (pay per execution!).
- **Azure Container Apps / AKS:** Runs Docker containers cleanly at scale.

## 3. Storage Services
- **Blob Storage:** Unstructured files (images, videos, PDFs, backups) in Hot, Cool, Cold, or Archive tiers.
- **Azure Files:** Managed SMB/NFS network file shares (`Z:\` drive in the cloud).
- **Queue Storage:** Simple message queues between decoupled services.

## 4. Networking Basics
- **Virtual Network (VNet):** Your private isolated network in Azure.
- **NSG (Network Security Group):** Firewall rules allowing/denying inbound & outbound traffic by IP/port.
- **Load Balancer vs. Application Gateway:** Load Balancer routes Layer-4 (TCP/UDP) traffic; Application Gateway routes Layer-7 (HTTP/HTTPS URL paths + WAF).

## 5. Databases
- **Azure SQL Database:** Managed relational SQL Server (tables, joins, ACID transactions).
- **Azure Cosmos DB:** Globally distributed, ultra-low-latency (<10ms) NoSQL database (Document, MongoDB, Gremlin, Table APIs).
