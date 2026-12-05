# AZ-204 Day 1: Azure App Service (Plans, Scaling, Slots & Diagnostics)

## 1. App Service Plans & Pricing Tiers
An **App Service Plan** is the underlying VM compute farm:
- **Free / Shared:** Dev/test only; no custom domains/SLA; shared CPU.
- **Basic (B1–B3):** Dedicated VMs, manual scaling only, **no Deployment Slots**.
- **Standard (S1–S3) & Premium (P1v3+):** Auto-scaling, **Deployment Slots** (5 in Standard, 20 in Premium), VNet integration, daily backups.

## 2. Deployment Slots & Zero-Downtime Swaps (Exam Favorite!)
Instead of deploying directly to `production` (causing downtime/cold-start errors), deploy to a **`staging` slot**, run smoke tests, and **Swap**:
- **What Swaps?** App code, general settings, and *non-slot-sticky* app settings/connection strings.
- **What Stays Pinned to the Slot?** Settings marked **Deployment slot setting** (e.g., `StagingDbConnectionString`), custom domains, and Managed Identity!
- **Why Swapping Has Zero Downtime:** Azure warms up the `staging` worker process *before* switching the VIP routing pointer.

## 3. CLI & Diagnostics
```bash
az webapp deployment slot create -n my-app -g rg-dev --slot staging
az webapp deployment slot swap -n my-app -g rg-dev --slot staging --target-slot production
az webapp log tail -n my-app -g rg-dev
```
Enable **Application Logging** (`Filesystem` auto-turns off after 12 hours; `Blob` is persistent) and **Web Server Logging**.

## 4. Exam Check
**Q:** After swapping `staging` into `production`, `production` accidentally starts writing to the staging database! Why?
<details><summary><strong>Answer</strong></summary>The `DbConnectionString` setting was **not** checked as a **Deployment slot setting** (slot-sticky), so it swapped along with the code!</details>
