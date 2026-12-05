# AZ-204 Domain 3: Implement Azure Security

## 1. Microsoft Entra ID & MSAL (OAuth 2.0 / OIDC)
- **Authentication (AuthN):** *"Who are you?"* (ID Token via OpenID Connect).
- **Authorization (AuthZ):** *"What can you access?"* (Access Token via OAuth 2.0).
- **MSAL (Microsoft Authentication Library):**
  - **Interactive / Public Client (`PublicClientApplicationBuilder`):** Mobile, desktop, or SPA apps.
  - **Daemon / Confidential Client (`ConfidentialClientApplicationBuilder`):** Backend APIs using Client Credentials (`AcquireTokenForClient`) or On-Behalf-Of (OBO).

---

## 2. Managed Identities (Zero Passwords in Code!)
Never put SQL passwords, Storage keys, or Key Vault secrets in `appsettings.json`!
**Managed Identity** gives your Azure App Service or Azure Function an automatic Entra ID identity:
- **System-Assigned:** Tied 1-to-1 to a single resource's lifecycle (deleted when the resource is deleted).
- **User-Assigned:** Standalone identity shared across multiple resources (e.g., 5 microservices).

In .NET (`Azure.Identity`), **`DefaultAzureCredential()`** automatically uses Managed Identity in Azure and your VS Code / `az login` identity locally!

---

## 3. Azure Key Vault & Shared Access Signatures (SAS)
- **Azure Key Vault:** Stores **Secrets** (connection strings, API keys), **Keys** (RSA/EC encryption), and **Certificates**. Prefer **Azure RBAC** (`Key Vault Secrets User`) over legacy Access Policies.
- **App Service Key Vault Reference:** `@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/DbConn/)`
- **SAS (Shared Access Signatures):** Time-limited, permission-scoped URLs for Blob Storage:
  - **User Delegation SAS (Most Secure!):** Signed with **Entra ID** credentials instead of the Storage Account key.
  - **Service SAS / Account SAS:** Signed with the Storage Account key (use Stored Access Policies so you can revoke them without rotating keys!).

---

## Hands-On Lab: Grant Managed Identity Access to Key Vault
```bash
az webapp identity assign -n my-az204-api -g rg-az204-lab
az keyvault create -n kv-az204-$RANDOM -g rg-az204-lab -l eastus --enable-rbac-authorization true
# Assign "Key Vault Secrets User" RBAC role to the Web App's PrincipalId
```
