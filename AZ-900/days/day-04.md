# AZ-900 Day 4: Azure Compute Services (VMs, Scale Sets, App Service, Functions, Containers)

## 1. Choosing the Right Compute Service
| Service | Category | When to Use It |
|---|---|---|
| **Azure Virtual Machines (VMs)** | IaaS | Full OS control, lift-and-shift legacy software |
| **VM Scale Sets (VMSS)** | IaaS | Auto-scale hundreds of identical VMs together |
| **Azure Virtual Desktop (AVD)** | Desktop | Cloud-hosted Windows 11 desktops for remote staff |
| **Azure App Service** | PaaS | Managed Web Apps & REST APIs (auto-scaling, slots) |
| **Azure Functions** | Serverless | Short event-driven code; scales to 0 (pay per run) |
| **Azure Container Instances (ACI)** | Containers | Run a single Docker container fast, no orchestration |
| **Azure Kubernetes Service (AKS)** | Containers | Full Kubernetes orchestration for complex microservices |

## 2. Exam Check
**Q:** You need to run a lightweight script only when a new file is uploaded to Blob Storage, paying nothing while idle. Which compute service fits best?
<details><summary><strong>Answer</strong></summary><strong>Azure Functions</strong> (serverless Consumption plan scales to zero when idle).</details>
