# Enterprise Azure Platform — Production-Grade Terraform Repository

## Overview

This repository is a production-style Azure platform automation framework built using:

- Terraform
- AzureRM Provider
- Azure Policy
- Azure Landing Zones
- Azure DevOps
- GitOps
- FinOps
- Zero Trust Security
- Observability
- Enterprise Governance

Designed for enterprise-scale cloud environments on Microsoft Azure.

---

# Repository Structure

```text
azure-platform/
│
├── bootstrap/
│   ├── backend/
│   ├── keyvault/
│   └── identity/
│
├── global/
│   ├── providers.tf
│   ├── backend.tf
│   ├── versions.tf
│   ├── locals.tf
│   └── variables.tf
│
├── modules/
│   ├── management-groups/
│   ├── policy-definitions/
│   ├── policy-initiatives/
│   ├── policy-assignments/
│   ├── networking/
│   ├── firewall/
│   ├── route-tables/
│   ├── private-endpoints/
│   ├── diagnostics/
│   ├── keyvault/
│   ├── aks/
│   ├── acr/
│   ├── monitoring/
│   ├── defender/
│   ├── sentinel/
│   ├── budgets/
│   ├── backup/
│   ├── role-assignments/
│   ├── alerts/
│   └── tagging/
│
├── live/
│   ├── platform/
│   ├── prod/
│   ├── nonprod/
│   └── sandbox/
│
├── pipelines/
│   ├── azure-pipelines.yml
│   ├── validate.yml
│   ├── security.yml
│   ├── plan.yml
│   └── apply.yml
│
├── scripts/
│   ├── tfsec.sh
│   ├── checkov.sh
│   ├── trivy.sh
│   ├── cost.sh
│   └── deploy.sh
│
├── gitops/
│   ├── flux/
│   └── argocd/
│
├── terragrunt.hcl
├── README.md
└── .gitignore
```

---

# Global Terraform Configuration

## global/providers.tf

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.100"
    }
  }
}

provider "azurerm" {
  features {}
}
```

---

## global/backend.tf

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod"
    storage_account_name = "corpterraformstate"
    container_name       = "tfstate"
    key                  = "platform/prod.tfstate"
  }
}
```

---

# Key Vault Module

## modules/keyvault/main.tf

```hcl
data "azurerm_client_config" "current" {}

resource "azurerm_key_vault" "kv" {
  name                = "corp-kv-prod"
  location            = var.location
  resource_group_name = var.resource_group_name
  tenant_id           = data.azurerm_client_config.current.tenant_id

  sku_name = "premium"

  purge_protection_enabled   = true
  soft_delete_retention_days = 90

  public_network_access_enabled = false
}
```

---

# Azure Firewall Module

## modules/firewall/main.tf

```hcl
resource "azurerm_firewall" "fw" {
  name                = "corp-firewall"
  location            = var.location
  resource_group_name = var.resource_group_name

  sku_name = "AZFW_VNet"
  sku_tier = "Premium"
}
```

---

# AKS Enterprise Module

## modules/aks/main.tf

```hcl
resource "azurerm_kubernetes_cluster" "aks" {
  name                = "corp-aks-prod"
  location            = var.location
  resource_group_name = var.resource_group_name
  dns_prefix          = "corpaks"

  default_node_pool {
    name                 = "system"
    vm_size              = "Standard_D4s_v5"
    auto_scaling_enabled = true
    min_count            = 2
    max_count            = 10
  }

  identity {
    type = "SystemAssigned"
  }

  azure_policy_enabled = true

  workload_identity_enabled = true

  image_cleaner_enabled = true
}
```

---

# Monitoring Module

## modules/monitoring/main.tf

```hcl
resource "azurerm_log_analytics_workspace" "law" {
  name                = "corp-law-prod"
  location            = var.location
  resource_group_name = var.resource_group_name

  sku               = "PerGB2018"
  retention_in_days = 90
}
```

---

# Budget Governance

## modules/budgets/main.tf

```hcl
resource "azurerm_consumption_budget_subscription" "budget" {
  name            = "enterprise-budget"
  subscription_id = var.subscription_id

  amount     = 10000
  time_grain = "Monthly"
}
```

---

# Azure Policy Example

## modules/policy-definitions/main.tf

```hcl
resource "azurerm_policy_definition" "deny_public_ip" {
  name         = "deny-public-ip"
  policy_type  = "Custom"
  mode         = "All"
  display_name = "Deny Public IP"

  policy_rule = file("${path.module}/deny-public-ip.json")
}
```

---

# Azure DevOps Pipeline

## pipelines/azure-pipelines.yml

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

stages:

- stage: Validate
  jobs:
  - job: TerraformValidate
    steps:
    - script: terraform init
    - script: terraform validate

- stage: Security
  jobs:
  - job: SecurityScan
    steps:
    - script: bash scripts/tfsec.sh
    - script: bash scripts/checkov.sh

- stage: Plan
  jobs:
  - job: TerraformPlan
    steps:
    - script: terraform plan -out=tfplan

- stage: Apply
  jobs:
  - job: TerraformApply
    steps:
    - script: terraform apply -auto-approve tfplan
```

---

# Security Scanning

## scripts/tfsec.sh

```bash
#!/bin/bash

tfsec .
```

## scripts/checkov.sh

```bash
#!/bin/bash

checkov -d .
```

---

# GitOps Example

## gitops/flux/install.yaml

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: platform-config
spec:
  interval: 1m
  url: https://github.com/company/platform-config
```

---

# Enterprise Features Included

| Capability | Included |
|---|---|
| Landing Zones | Yes |
| Azure Policy | Yes |
| Governance-as-Code | Yes |
| FinOps | Yes |
| Zero Trust | Yes |
| Hub-Spoke Networking | Yes |
| Private Endpoints | Yes |
| RBAC | Yes |
| AKS Enterprise | Yes |
| Monitoring | Yes |
| Defender | Yes |
| Sentinel SIEM | Yes |
| Backup & DR | Yes |
| GitOps | Yes |
| Security Scanning | Yes |
| CI/CD | Yes |
| Cost Governance | Yes |
| Policy Remediation | Yes |

---

# Deployment Steps

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

---

# Recommended Enterprise Tools

| Tool | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| Terragrunt | Multi-environment orchestration |
| tfsec | Terraform security scanning |
| Checkov | Compliance scanning |
| Trivy | Vulnerability scanning |
| Infracost | Cost estimation |
| Azure Policy | Governance |
| Azure DevOps | CI/CD |
| FluxCD | Git