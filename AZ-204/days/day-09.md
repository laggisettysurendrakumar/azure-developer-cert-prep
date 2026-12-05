# AZ-204 Day 9: Azure API Management (APIM) & Edge Routing

## 1. Why Put APIM in Front of Your APIs?
APIM acts as a single, governed front door for App Service, Azure Functions, and legacy APIs:
- **Products & Subscriptions:** Group APIs (`Starter`, `Enterprise`) and issue `Ocp-Apim-Subscription-Key` headers.
- **Developer Portal:** Auto-generated interactive Swagger/OpenAPI docs for consumers.

## 2. APIM XML Policies (Know All 4 Sections!)
Policies execute in order: `<inbound>` → `<backend>` → `<outbound>` (and `<on-error>` if anything fails):
```xml
<policies>
  <inbound>
    <base />
    <validate-jwt header-name="Authorization" failed-validation-httpcode="401">
      <openid-config url="https://login.microsoftonline.com/{tenant}/.well-known/openid-configuration" />
      <required-claims><claim name="aud"><value>api://my-api</value></claim></required-claims>
    </validate-jwt>
    <rate-limit-by-key calls="60" renewal-period="60" counter-key="@(context.Request.IpAddress)" />
  </inbound>
  <backend><base /></backend>
  <outbound>
    <base />
    <set-header name="X-Powered-By" exists-action="delete" />
  </outbound>
  <on-error><base /></on-error>
</policies>
```
> **Exam Trap:** Never remove `<base />` unless you intentionally want to skip Product/Global-level policies!

## 3. Mock Responses & Caching
- `<mock-response status-code="200" content-type="application/json" />` lets frontend teams build against APIM before the backend is ready.
- `<cache-lookup>` (inbound) + `<cache-store>` (outbound) caches GET responses right at the gateway.
