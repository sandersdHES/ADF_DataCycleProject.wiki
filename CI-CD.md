# CI/CD

[[Home]] > CI/CD

Three GitHub Actions workflows automate ADF validation, ADF deployment, and SQL schema deployment. All are in [`.github/workflows/`](https://github.com/sandersdHES/ADF_DataCycleProject/tree/main/.github/workflows).

---

## Workflows at a glance

| Workflow | File | Trigger | What it does |
|---|---|---|---|
| **Validate** | `validate.yml` | Pull request touching `adf/**` | Checks ADF source JSON consistency |
| **Deploy ADF** | `deploy-adf.yml` | Push to `main` touching `adf/**` or `sql/**` | Two parallel jobs: deploy ADF + deploy SQL schema and security |

---

## `validate.yml` — PR gate

Runs [`Azure/data-factory-validate-action@v1.1.4`](https://github.com/Azure/data-factory-validate-action) against the `adf/` directory on any pull request that touches `adf/**`.

Catches broken cross-references between pipelines, datasets, and linked services before merge.

---

## `deploy-adf.yml` — push to main

Triggered when `adf/**` or `sql/**` files change on `main`. Contains **two parallel jobs** that both use the same `environment: prod` and OIDC identity.

### Job 1 — `deploy` (ADF)

1. **Export ARM** — `Azure/data-factory-export-action@v1.2.1` builds `ARMTemplateForFactory.json` from the source JSON in `adf/`. No `adf_publish` branch required.
2. **Deploy** — `Azure/data-factory-deploy-action@v1.2.0` stops active triggers, deploys the linked-template master (SAS-staged), then restarts triggers.

### Job 2 — `deploy-sql` (SQL schema and security)

1. **Get SQL password** — `az keyvault secret show` retrieves `Admin-SQL-Password` from Key Vault using the OIDC token. The value is masked immediately (`::add-mask::`). No SQL credentials are stored in GitHub.
2. **Deploy `deploy_schema.sql`** — `sqlcmd` with a 3-attempt retry loop (handles serverless DB resume, which can take up to 60 s).
3. **Deploy `deploy_security.sql`** — `sqlcmd` with `-v SQL_USER_PASSWORD=...` so the one-time user-creation guard can use it if the user doesn't exist yet. On production where the user already exists, the `IF NOT EXISTS` block is skipped and the variable is unused.

The two jobs run in parallel — neither depends on the other. A failure in one does not cancel the other.

---

## Authentication — OIDC with User-Assigned Managed Identity

The workflows authenticate to Azure via **OpenID Connect (OIDC)** using a **User-Assigned Managed Identity (UAMI)** named `gh-datacycle-oidc`.

### Why UAMI instead of an App Registration?

An App Registration is an Azure AD tenant object — creating one requires the "Application Developer" role (or Global Admin), which IT departments typically restrict. A UAMI is an **Azure resource** that any subscription Owner can create without IT involvement. `azure/login@v2` supports both identically — the workflow needs no changes if the identity type changes.

### UAMI configuration

The identity `gh-datacycle-oidc` lives in the same resource group as `group3-df` and carries:

- **Contributor** role on the resource group (sufficient for ADF ARM deploys and Key Vault secret reads)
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

No SQL credentials are stored in GitHub. The `deploy-sql` job retrieves `Admin-SQL-Password` from Key Vault at runtime using the OIDC token.

---

## Dependabot

`.github/dependabot.yml` runs **weekly updates** for the GitHub Actions ecosystem, keeping `Azure/data-factory-*-action` pinned versions current.

---

## What is NOT in CI

Infrastructure changes (Bicep, Databricks cluster) are not part of day-to-day CI. See [[Infrastructure and IaC]] for the full-rebuild path.

---

*For the secrets consumed at runtime (Key Vault, ADLS), see [[Secrets and Configuration]].*
