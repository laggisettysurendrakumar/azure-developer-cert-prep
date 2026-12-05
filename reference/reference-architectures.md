# Reference Architectures (AZ-204 Real-World Patterns)

## 1. Secure Web API + Managed Identity + Key Vault + Redis
```text
[Client] ──▶ [Azure Front Door / WAF] ──▶ [APIM Gateway (<validate-jwt>)]
                                                  │
                                                  ▼
[Application Insights] ◀── [App Service (.NET API + Staging Slot)]
                                 │               │
                    (Managed Identity)     (Cache-Aside)
                                 ▼               ▼
                        [Azure Key Vault]  [Azure Cache for Redis]
                                                 │ (Cache Miss)
                                                 ▼
                                          [Azure Cosmos DB]
```

## 2. Event-Driven Real-Time Order Processing (Matches `AZ-204/Cosmos DB/Realtime-CosmosDb-example`)
```text
[Commerce.OrderApi] ──(Write Order)──▶ [Azure Cosmos DB (Orders)]
                                                 │
                                          (Change Feed)
                                                 ▼
                              [Commerce.OrderProcessor (Azure Function)]
                                     │                        │
                                     ▼                        ▼
                        [Service Bus / Event Grid]   [Inventory Update]
```
