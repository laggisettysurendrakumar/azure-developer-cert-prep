# AZ-900 Module 1: Cloud Concepts (Plain-English Guide)

## 1. What is Cloud Computing?
Instead of buying physical servers, wiring cables, and renting a server room, **Cloud Computing** lets you rent computing power, storage, and databases over the internet and pay only for what you use.

### CapEx vs. OpEx
- **CapEx (Capital Expenditure):** Buying your own physical servers upfront (large upfront cost, depreciates over years).
- **OpEx (Operational Expenditure):** Renting Azure services monthly/hourly based on usage (no huge upfront hardware bill).

---

## 2. IaaS vs. PaaS vs. SaaS (The Pizza Analogy!)
| Model | You Manage | Cloud Provider Manages | Azure Example |
|---|---|---|---|
| **IaaS** *(Renting a kitchen)* | OS updates, runtime, app, data | Physical servers, storage, networking | **Azure Virtual Machines (VMs)** |
| **PaaS** *(Ordering delivery)* | Your app code & data | OS patching, runtime, scaling, servers | **Azure App Service, Azure Functions, Azure SQL** |
| **SaaS** *(Dining out)* | Just your user data & config | Everything (app, OS, servers) | **Microsoft 365, Dynamics 365** |

---

## 3. Shared Responsibility Model & Regions
- **Shared Responsibility:** You **always** own your **Data, Accounts, and Identities**—even in SaaS! Microsoft **always** owns the physical datacenter, physical network, and physical hosts.
- **Regions & Availability Zones (AZs):**
  - **Region:** A geographic area with datacenters (e.g., *East US*, *Central India*).
  - **Availability Zones:** Physically separate datacenters (separate power, cooling, network) inside one Region—protecting against a datacenter outage.

---

## 4. Quick Interactive Check
**Q:** You want to deploy a .NET Web API without managing Windows/Linux OS security patches. Which model should you choose?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**PaaS** (such as **Azure App Service**)—Microsoft handles OS patching and runtime maintenance while you focus purely on your code.

</details>
