# AZ-900 Module 3: Security, Governance & Pricing

## 1. Identity & Access Control
- **Microsoft Entra ID (formerly Azure AD):** Cloud identity provider (users, groups, SSO, MFA, Conditional Access).
- **RBAC (Role-Based Access Control):** Controls *who* can do *what* on *which* Azure resources (`Owner`, `Contributor`, `Reader`). Follow **Least Privilege**!
- **Zero Trust Principle:** *"Never trust, always verify"*—verify explicitly, use least privilege, assume breach.

## 2. Governance & Compliance Tools
- **Azure Policy:** Enforces organizational rules automatically (e.g., *"Deny creating VMs outside East US"* or *"Require a `CostCenter` tag on all Resource Groups"*).
- **Resource Locks:** Prevents accidental changes/deletions even by an `Owner`!
  - `CanNotDelete`: Can read and modify, **cannot delete**.
  - `ReadOnly`: Can read only, **cannot modify or delete**.
- **Tags:** Key-value labels (`Environment: Prod`, `Owner: TeamA`) used for cost chargeback reporting.

## 3. Cost Management & SLAs
- **Pricing Calculator:** Estimate monthly costs *before* deploying.
- **TCO Calculator:** Compare on-premises datacenter cost vs. moving to Azure.
- **Composite SLA:** If App Service has `99.95%` SLA and Azure SQL has `99.99%` SLA, the combined app SLA is `99.95% × 99.99% ≈ 99.94%`.

---

## Quick Interactive Check
**Q:** A Production Resource Group has a `CanNotDelete` lock, and an `Owner` tries to delete a database inside it. What happens?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**Blocked!** Even an `Owner` cannot delete a locked resource until they explicitly remove the Resource Lock first.

</details>
