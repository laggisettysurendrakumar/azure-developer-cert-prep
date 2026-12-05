# Azure CLI (`az`) Cheat Sheet for AZ-204

```bash
# 1. Login & Subscriptions
az login
az account list -o table
az account set --subscription "<subscription-id>"

# 2. Resource Groups
az group create -n rg-dev -l eastus
az group delete -n rg-dev --yes --no-wait

# 3. App Service & Slots
az appservice plan create -n plan-dev -g rg-dev --sku S1 --is-linux
az webapp create -n app-dev-$RANDOM -g rg-dev -p plan-dev --runtime "DOTNETCORE:8.0"
az webapp deployment slot create -n app-dev -g rg-dev --slot staging
az webapp deployment slot swap -n app-dev -g rg-dev --slot staging --target-slot production

# 4. Managed Identity & Key Vault
az webapp identity assign -n app-dev -g rg-dev
az keyvault create -n kv-dev-$RANDOM -g rg-dev -l eastus --enable-rbac-authorization true
az keyvault secret set --vault-name kv-dev -n DbConn --value "Server=..."

# 5. Storage & SAS
az storage account create -n stdev$RANDOM -g rg-dev -l eastus --sku Standard_LRS
az storage container create --account-name stdev -n uploads

# 6. Containers (ACR & Container Apps)
az acr create -n acrdev$RANDOM -g rg-dev --sku Basic
az acr build --registry acrdev --image order-api:v1 .
```
