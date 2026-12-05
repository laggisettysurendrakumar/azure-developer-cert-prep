# AZ-204 Day 4: Azure Blob Storage (.NET SDK, Leases, Lifecycle & SAS)

## 1. Blob Storage .NET SDK (`Azure.Storage.Blobs`)
Know the 3 core client classes:
1. `BlobServiceClient` → Storage Account level (list containers)
2. `BlobContainerClient` → Container level (`CreateIfNotExistsAsync()`, list blobs)
3. `BlobClient` → Single blob (`UploadAsync()`, `DownloadToAsync()`, `SetMetadataAsync()`)

### Properties vs. Metadata
- **System Properties:** `ContentType`, `ContentLength`, `ETag` (optimistic concurrency!).
- **Custom Metadata:** Key-value `IDictionary<string, string>` (`client.SetMetadataAsync(meta)`).

## 2. Blob Leases (Concurrency Locking)
Acquire a lease (`15–60 seconds` or `-1` infinite) via `BlobLeaseClient`:
- While leased, **only callers passing the matching `LeaseId`** can modify or delete the blob—preventing race conditions!

## 3. Lifecycle Management & Rehydration
- **Rehydrating an `Archive` blob:** You cannot read an Archived blob directly—call `SetAccessTier(AccessTier.Cool)` (Standard priority = up to 15 hrs; **High priority** = <1 hr for blobs <10 GB).

## 4. Shared Access Signatures (SAS)
- **User Delegation SAS (Best):** Signed with **Entra ID** credentials (`GetUserDelegationKeyAsync`)—no Storage Account key needed!
- **Stored Access Policy:** Defined on a Container (max 5 per container) so you can **revoke** a Service SAS instantly without rotating the Storage Account key.
