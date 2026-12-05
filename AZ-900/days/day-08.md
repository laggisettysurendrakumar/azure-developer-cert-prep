# AZ-900 Day 8: Identity & Security — Entra ID, Zero Trust & Defense in Depth

## 1. Microsoft Entra ID (Formerly Azure AD)
Entra ID is Azure's cloud identity & access management service:
- **Authentication (AuthN):** Proving *who you are* (password, **MFA**, Passwordless).
- **Authorization (AuthZ):** Checking *what you are allowed to do* (RBAC).
- **Single Sign-On (SSO):** Sign in once, access M365, Azure Portal, and SaaS apps seamlessly.
- **Conditional Access:** *If/Then* security rules (e.g., *"If signing in from an untrusted country, require MFA or block access"*).
- **External Identities (B2B / B2C):** Collaborate with external partners (B2B) or let customers sign into your consumer app (Entra External ID).

## 2. Zero Trust & Defense in Depth
- **Zero Trust:** *"Verify explicitly, Use least privilege, Assume breach."* Never trust a request just because it came from inside the corporate network!
- **Defense in Depth (7 Layers):** Physical → Identity & Access → Perimeter (DDoS/Firewall) → Network (NSG) → Compute → Application → Data (Encryption).
- **Microsoft Defender for Cloud:** Unified security posture management (Secure Score) and threat protection across Azure & hybrid workloads.
