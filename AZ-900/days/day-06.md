# AZ-900 Day 6: Azure Storage — Services, Access Tiers & Redundancy

## 1. The 4 Core Storage Services
- **Blob Storage:** Massive object store for unstructured files (images, PDFs, backups, video).
- **Azure Files:** Managed SMB/NFS cloud file shares (mount as a network drive across multiple VMs).
- **Queue Storage:** Simple asynchronous message queue (up to 64 KB/message).
- **Table Storage:** Simple, low-cost NoSQL key-attribute store.

## 2. Blob Access Tiers (Cost vs. Retrieval Speed)
- **Hot:** Frequent access (highest storage cost, lowest access cost).
- **Cool:** Infrequent access, stored **≥ 30 days**.
- **Cold:** Rarely accessed, stored **≥ 90 days**.
- **Archive:** Offline tier (**≥ 180 days**)—lowest storage cost, takes **hours to rehydrate** before reading!

## 3. Storage Redundancy (Know Every Acronym!)
- **LRS (Locally Redundant):** 3 copies in **1 datacenter** (11 nines durability). Lowest cost.
- **ZRS (Zone-Redundant):** 3 copies across **3 Availability Zones** in 1 Region (12 nines).
- **GRS (Geo-Redundant):** LRS in primary region + async copy to **paired region** (16 nines).
- **RA-GRS / GZRS / RA-GZRS:** Adds **Read-Access** to the secondary region even when primary is healthy!

## 4. Storage Migration Tools
- **AzCopy:** Fast CLI tool for uploading/downloading blobs (`azcopy copy`).
- **Azure Storage Explorer:** GUI desktop app to browse blobs, queues, and files.
- **Azure File Sync:** Syncs on-premises Windows File Server folders with Azure Files.
