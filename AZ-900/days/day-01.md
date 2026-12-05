# AZ-900 Day 1: Cloud Computing, Shared Responsibility & CapEx vs. OpEx

## 1. What is Cloud Computing? (Plain-English Intuition)
Instead of buying physical servers, air conditioning, and backup generators in your office (**On-Premises**), Cloud Computing lets you **rent** compute, storage, and networking over the internet—scaling up in seconds when traffic spikes and paying only for what you use (**Consumption-based model**).

### CapEx vs. OpEx (Heavily Tested!)
- **CapEx (Capital Expenditure):** Upfront spending on physical hardware (servers, buildings) that loses value over time.
- **OpEx (Operational Expenditure):** Ongoing pay-as-you-go monthly/hourly spending for cloud services—no upfront hardware purchase.

## 2. The Shared Responsibility Model
Moving to the cloud does **NOT** mean Microsoft handles 100% of security!
- **Microsoft ALWAYS owns:** Physical datacenters, physical hosts, physical network.
- **Customer ALWAYS owns:** **Data, Accounts, Identities, Devices**.
- **Shared/Varies by model:** OS patching, network controls, and app configuration (Microsoft handles more as you move from IaaS → PaaS → SaaS).

## 3. Cloud Benefits (Know the Exact Exam Terms)
- **High Availability:** Stays online despite hardware failures (uptime SLAs).
- **Scalability:** *Vertical* (bigger CPU/RAM) vs. *Horizontal* (more servers).
- **Elasticity:** Auto-scales out during Black Friday and scales back in afterward.
- **Fault Tolerance / Disaster Recovery:** Survives a whole datacenter or region outage.

## 4. Exam Check
**Q:** Which expenditure model lets a startup avoid large upfront hardware purchases?
<details><summary><strong>Answer</strong></summary><strong>OpEx (Operational Expenditure)</strong> — pay-as-you-go cloud billing.</details>
