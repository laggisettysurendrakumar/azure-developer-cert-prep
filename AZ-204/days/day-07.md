# AZ-204 Day 7: Security — Entra ID (MSAL), Managed Identities & Key Vault

## 1. OAuth 2.0 & MSAL (`Microsoft.Identity.Client`)
- **Authorization Code Flow + PKCE:** SPAs, mobile, and web apps signing in users.
- **Client Credentials Flow:** Backend daemon/service calling another API with no signed-in user (`ConfidentialClientApplicationBuilder`).
- **On-Behalf-Of (OBO) Flow:** Middle-tier API calling a downstream API *as* the original signed-in user.

## 2. Managed Identities & `DefaultAzureCredential`
Stop storing secrets in `appsettings.json`!
- **System-Assigned Managed Identity:** Created on 1 resource (e.g., App Service); deleted automatically with that resource.
- **User-Assigned Managed Identity:** Independent resource shared across multiple apps/functions.
- **In .NET (`Azure.Identity`):**
  ```csharp
  var client = new SecretClient(new Uri("https://myvault.vault.azure.net/"), new DefaultAzureCredential());
  KeyVaultSecret secret = await client.GetSecretAsync("DbConnectionString");
  ```
  `DefaultAzureCredential` tries Environment Vars → Managed Identity (in Azure) → Visual Studio / Azure CLI (locally)!

## 3. Azure Key Vault Best Practices
- Use **Azure RBAC** (`Key Vault Secrets User` for apps, `Key Vault Secrets Officer` for admins).
- Enable **Soft Delete** (enabled by default, 90-day retention) and **Purge Protection** for production.
- **App Service Integration:** `@Microsoft.KeyVault(SecretUri=...)` in Application Settings (requires Managed Identity + `Get` secret permission).
