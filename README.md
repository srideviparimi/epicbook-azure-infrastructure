# infra-epicbook

Production-style Terraform project provisioning Azure infrastructure for a full-stack web application, integrated with Azure DevOps CI/CD pipelines.

## Architecture Overview

The infrastructure is split into two tiers — a **web (frontend)** layer and an **app (backend)** layer — each in its own subnet, with a shared MySQL Flexible Server for persistence.

```
Internet
   │
   ├── web-pip (Static Public IP) → web-nic → web VM (port 80, 22)
   │                                            Ubuntu 22.04 LTS
   │                                            Standard_D2s_v3
   │
   └── app-pip (Static Public IP) → app-nic → app VM (port 3000 from web-subnet, 22)
                                               Ubuntu 22.04 LTS
                                               Standard_D2s_v3
                                                    │
                                          MySQL Flexible Server
                                          (accessible from app-subnet only)
```

**Virtual Network:** `epicbook-vnet` — `10.0.0.0/16` (Canada Central)

| Subnet | CIDR | VM |
|---|---|---|
| `web-subnet` | `10.0.1.0/24` | Web/frontend VM |
| `app-subnet` | `10.0.2.0/24` | App/backend VM |

## Resources Provisioned

- **Virtual Network** with two subnets (web and app)
- **2 Linux VMs** (Ubuntu 22.04 LTS, Standard_D2s_v3) via a reusable `modules/vm` module
- **2 Public IPs** (Static, Standard SKU) — one per VM
- **2 NSGs** with inbound rules:
  - `web-nsg`: allows SSH (22) and HTTP (80) from anywhere
  - `app-nsg`: allows SSH (22) from anywhere; port 3000 only from `web-subnet`
- **Azure MySQL Flexible Server** (`epicbook-mysql1203`): MySQL 8.0.21, B_Standard_B2s, 20 GB storage, 7-day backup retention
- **MySQL database** (`epicbook`, utf8/utf8_unicode_ci)
- **MySQL firewall rules**: allow app-subnet (`10.0.2.0–10.0.2.255`) and Azure services

## Project Structure

```
epicbook/
├── main.tf                 # VNet, subnets, NSGs, NICs, MySQL, VM module calls
├── variables.tf            # Input variable declarations
├── outputs.tf              # Outputs: web/app public IPs and MySQL FQDN
├── provider.tf             # AzureRM provider configuration
├── azure-pipelines.yml     # Azure DevOps CI/CD pipeline
└── modules/
    └── vm/
        ├── main.tf         # Reusable Linux VM resource
        ├── variables.tf    # VM module input variables
        └── outputs.tf
```

## Variables

| Variable | Description | Default |
|---|---|---|
| `subscription_id` | Azure subscription ID | *(required)* |
| `admin_username` | VM admin username | *(required)* |
| `ssh_public_key` | SSH public key for VM access | *(required)* |
| `mysql_username` | MySQL administrator login | *(required)* |
| `mysql_password` | MySQL administrator password | *(required)* |
| `location` | Azure region | `Canada Central` |
| `resource_group_name` | Target resource group | `rg-epicbook` |
| `vm_roles` | VM tier names | `["web", "app"]` |

Sensitive values (`subscription_id`, `admin_username`, `ssh_public_key`, `mysql_username`, `mysql_password`) are supplied via a `terraform.tfvars` file.

## Outputs

| Output | Description |
|---|---|
| `web_public_ip` | Public IP of the frontend VM |
| `app_public_ip` | Public IP of the backend VM |
| `mysql_fqdn` | Fully qualified domain name of the MySQL Flexible Server |

## CI/CD Pipeline (Azure DevOps)

The `azure-pipelines.yml` pipeline triggers on pushes to `main` and runs on the self-hosted agent pool `epicbook`.

**Steps:**
1. **Install Terraform 1.5.7** — downloads and installs the binary from HashiCorp releases
2. **Download secure file** — retrieves `terraform.tfvars` from Azure DevOps secure file storage
3. **Terraform Init** — initialises with remote backend in Azure Storage:
   - Resource group: `rg-epicbook`
   - Storage account: `backendstorage12`
   - Container: `tfstate`
   - State key: `terraform.tfstate`
4. **Terraform Plan** — generates an execution plan using the secure `.tfvars` file
5. **Terraform Apply** — applies the plan automatically

The pipeline uses the `azure-conn` service connection for Azure authentication.

## Prerequisites

- Azure subscription with an existing resource group `rg-epicbook`
- Azure Storage account `backendstorage12` with a `tfstate` blob container (for remote state)
- Azure DevOps project with:
  - Service connection named `azure-conn`
  - Self-hosted agent pool named `epicbook`
  - Secure file `terraform.tfvars` uploaded to Library

## Local Usage

```bash
# Initialise with remote backend
terraform init

# Preview changes
terraform plan -var-file=terraform.tfvars

# Apply
terraform apply -var-file=terraform.tfvars

# Destroy all resources
terraform destroy -var-file=terraform.tfvars
```
