# AZ-900 Day 2: Service Models (IaaS, PaaS, SaaS) & Deployment Models

## 1. Service Models (The Pizza Analogy)
- **IaaS (Infrastructure as a Service):** Rent raw virtual hardware (**Azure VMs**). *You* patch Windows/Linux, install runtimes, and manage backups. Highest control, highest maintenance.
- **PaaS (Platform as a Service):** Rent a ready-to-run app platform (**Azure App Service, Azure SQL, Azure Functions**). Microsoft patches the OS and runtime; *you* deploy code and data.
- **SaaS (Software as a Service):** Rent finished software (**Microsoft 365, Dynamics 365**). *You* only manage users and data.

## 2. Deployment Models (Where the Cloud Lives)
- **Public Cloud:** Owned by Microsoft Azure, shared multi-tenant hardware (isolated per customer), zero hardware maintenance.
- **Private Cloud:** Dedicated to a single organization (on-prem or hosted)—maximum control/compliance, highest cost.
- **Hybrid Cloud:** Connects **On-Premises + Public Cloud** (e.g., keeping sensitive legacy SQL on-prem while bursting web traffic to Azure).

## 3. Exam Check
**Q:** A company wants to migrate an app that requires a custom Windows kernel driver not supported on App Service. Which model must they use?
<details><summary><strong>Answer</strong></summary><strong>IaaS (Azure Virtual Machines)</strong> — only IaaS gives full OS-level control.</details>
