# CI/CD

[[Home]] > CI/CD

Two GitHub Actions workflows automate ADF validation and deployment. Both are in [`.github/workflows/`](https://github.com/sandersdHES/ADF_DataCycleProject/tree/main/.github/workflows).

---

## Workflows at a glance

| Workflow | File | Trigger | What it does |
|---|---|---|---|
| **Validate** | `validate.yml` | Pull request touching `adf/**` | Checks ADF source JSON consistency (broken references, schema) |
| **Deploy ADF** | `deploy-adf.yml` | Push to `main` | Exports ARM from source JSON, deploys to `group3-df` |

---

## `validate.yml` — PR gate

Runs [`Azure/data-factory-validate-action@v1.1.4`](https://github.com/Azure/data-factory-validate-action) against the `adf/` directory on any pull request that touches `adf/**`.

Catches broken cross-references between pipelines, datasets, and linked services before merge — equivalent to clicking "Validate All" in ADF Studio.

---

## `deploy-adf.yml` — push to main

Runs on every push to `main`. Steps:

1. **Export ARM** — `Azure/data-factory-export-action@v1.1.4` builds `ARMTemplateForFactory.json` from the source JSON in `adf/`. No `adf_publish` branch required.
2. **Deploy** — `Azure/data-factory-deploy-action@v1.2.0` stops active triggers, deploys the linked-template master (using SAS-staged templates), then restarts triggers.

Both actions target the `prod` GitHub Environment — any job must be approved by environment reviewers before it can use the secrets.

---

## Authentication — OIDC with User-Assigned Managed Identity

The workflows authenticate to Azure via **OpenID Connect (OIDC)** using a **User-Assigned Managed Identity (UAMI)** named `gh-datacycle-oidc`.

### Why UAMI instead of an App Registration?

An App Registration is an Azure AD tenant object — creating one requires the "Application Developer" role (or Global Admin), which IT departments typically restrict. A UAMI is an **Azure resource** that any subscription Owner can create without IT involvement. `azure/login@v2` supports both identically — the workflow needs no changes if the identity type changes.

### UAMI configuration

The identity `gh-datacycle-oidc` lives in the same resource group as `group3-df` and carries:

- **Contributor** role on the resource group (sufficient for ADF ARM deploys)
- A **federated credential** pinned to `repo:sandersdHES/ADF_DataCycleProject:environment:prod` — only GitHub Actions jobs running under the `prod` environment can request a token for it

### Create the UAMI (one-time setup)

```bash
RG_NAME=<your-rg>
SUBSCRIPTION_ID=<your-sub-id>

az identity create \
  --name gh-datacycle-oidc \
  --resource-group "$RG_NAME"

CLIENT_ID=$(az identity show \
  --name gh-datacycle-oidc --resource-group "$RG_NAME" --query clientId -o tsv)

PRINCIPAL_ID=$(az identity show \
  --name gh-datacycle-oidc --resource-group "$RG_NAME" --query principalId -o tsv)

az role assignment create \
  --assignee-object-id "$PRINCIPAL_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Contributor" \
  --scope "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RG_NAME"

az identity federated-credential create \
  --name gh-datacycle-prod \
  --identity-name gh-datacycle-oidc \
  --resource-group "$RG_NAME" \
  --issuer "https://token.actions.githubusercontent.com" \
  --subject "repo:sandersdHES/ADF_DataCycleProject:environment:prod" \
  --audiences "api://AzureADTokenExchange"
```

---

## GitHub Environment `prod` — required values

Create under **Settings → Environments → New environment → `prod`**.

### Secrets (scoped to the environment)

| Secret | Value |
|---|---|
| `AZURE_CLIENT_ID` | Client ID (UUID) of the `gh-datacycle-oidc` UAMI |
| `AZURE_TENANT_ID` | Azure AD tenant ID (`az account show --query tenantId -o tsv`) |
| `AZURE_SUBSCRIPTION_ID` | Target subscription ID (`az account show --query id -o tsv`) |

### Variables (plain text — not secrets)

| Variable | Value |
|---|---|
| `AZURE_RESOURCE_GROUP` | Resource group containing `group3-df` |
| `AZURE_ADF_NAME` | `group3-df` |

---

## Dependabot

`.github/dependabot.yml` runs **weekly updates** for the GitHub Actions ecosystem, keeping `Azure/data-factory-*-action` pinned versions current.

---

## What is NOT in CI

Infrastructure changes (Bicep, SQL DDL, Databricks cluster) are not part of day-to-day CI. See [[Infrastructure and IaC]] for the full-rebuild path.

---

*For the secrets consumed at runtime (Key Vault, ADLS), see [[Secrets and Configuration]].*
