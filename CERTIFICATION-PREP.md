# Azure Certification Preparation Guide (AZ-900 & AZ-204)

This guide covers **exam logistics, study strategy, and exam-day tactics** so you pass both **AZ-900 (Azure Fundamentals)** and **AZ-204 (Azure Developer Associate)** on your first attempt.

---

## 1. Exam Facts at a Glance

| Detail | AZ-900 (Fundamentals) | AZ-204 (Developer Associate) |
|---|---|---|
| **Target Audience** | Beginners to cloud & Azure | Developers building/deploying cloud apps (C# / Node / Python / CLI) |
| **Passing Score** | **700 / 1000** | **700 / 1000** |
| **Duration** | ~45–60 minutes | ~100–120 minutes |
| **Question Types** | Multiple choice, drag-and-drop, true/false | Multiple choice, code completion (C#/CLI/JSON), **Case Studies** |
| **Open-Book MS Learn?** | No (Fundamentals exams are closed-book) | **Yes!** Role-based exams include an in-exam **Microsoft Learn** search pane |

> **AZ-204 Pro Tip:** During the AZ-204 exam, you have access to **Microsoft Learn** inside the exam browser (without leaving the test). Practice searching exact CLI commands (`az webapp deployment slot`) or SDK class names (`BlobLeaseClient`) quickly—but don't rely on it for every question or you'll run out of time!

---

## 2. Recommended 20-Day Study Schedule

- **Phase 1 (Days 1–10): [AZ-900 10-Day In-Depth Plan](./AZ-900/README.md)**  
  *60–90 mins/day.* Build rock-solid cloud intuition, core Azure services, networking, redundancy, governance, and cost management. Take [AZ-900 Practice Questions](./AZ-900/practice-questions.md) + official Microsoft Learn free Practice Assessment (target **85%+** before booking).
- **Phase 2 (Days 1–10): [AZ-204 10-Day In-Depth Plan](./AZ-204/README.md)**  
  *90–120 mins/day.* Master Compute, Storage/Cosmos DB, Security/Managed Identity, App Insights/Redis, and Service Bus/Event Grid/APIM. Run the `.NET` Cosmos DB projects in `AZ-204/Cosmos DB/` and target **80%+** on MS Learn AZ-204 practice assessments.

---

## 3. Case-Study Strategy (AZ-204)
1. **Read the questions first**, then scan the Case Study requirements for constraints (*"zero secrets in config"*, *"must process in FIFO order"*, *"lowest RU cost"*).
2. **Watch for "Cannot go back" sections:** In Microsoft exams, Yes/No series questions lock once you click Next.
3. **Never leave blanks:** There is no penalty for guessing.
