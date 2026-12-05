# AZ-900 Day 9: Governance, Compliance & Cost Management

## 1. Access & Governance Controls
- **Azure RBAC:** Grants `Owner`, `Contributor` (can create/edit everything, *cannot* grant access to others), or `Reader` at Management Group, Subscription, Resource Group, or Resource scope.
- **Azure Policy:** Enforces compliance rules (*Allowed Locations*, *Allowed VM SKUs*, *Require Tags*).
- **Resource Locks:** `CanNotDelete` vs. `ReadOnly` (blocks deletion/modification even by `Owner`).
- **Azure Blueprints / Deployment Environments:** Repeatable governance templates.
- **Microsoft Purview:** Unified data governance, sensitivity labeling, and compliance mapping.

## 2. Cost Management Factors & Tools
What affects Azure costs? **Resource type & tier**, **Region**, **Data egress (outbound bandwidth)** *(inbound data is usually free!)*, and **Reserved Instances / Savings Plans** (1-year or 3-year commitments save up to 72%!).
- **Azure Pricing Calculator:** Estimate future cloud spend.
- **TCO Calculator:** Compare on-prem vs. Azure 5-year savings.
- **Azure Cost Management + Billing:** Track current spend, set **Budgets**, and trigger **Cost Alerts**.
