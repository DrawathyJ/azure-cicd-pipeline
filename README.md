# Automated Azure CI/CD Pipeline

Automated infrastructure provisioning and web deployment pipeline using **Terraform**, **Jenkins**, **Microsoft Azure**, and **Nginx**.

Source code lives in GitHub, Terraform defines and provisions the Azure infrastructure as code, and Jenkins validates, packages, and deploys the web application to an Ubuntu 22.04 VM running Nginx over SSH.

## Architecture

```mermaid
flowchart LR
    Dev["GitHub Push"] --> Jenkins["Jenkins Pipeline"]
    Jenkins --> Validate["Validate HTML"]
    Validate --> Package["Package & Archive"]
    Package -->|"DEPLOY_TO_AZURE=true"| Deploy["SCP / SSH Deploy"]
    TF["Terraform (azurerm ~> 4.0)"] -.->|"Provisions"| VM["Azure Ubuntu 22.04 VM + Nginx"]
    Deploy --> VM
```

### Infrastructure provisioned by Terraform (`terraform/main.tf`)
- **Resource Group** (`<project>-rg`) in the configured Azure region (default: `Central India`)
- **Virtual Network** (`10.0.0.0/16`) and **Subnet** (`10.0.1.0/24`)
- **Standard Static Public IP** and **Network Interface**
- **Network Security Group** allowing inbound HTTP (`80`) and CIDR-restricted SSH (`22`)
- **Ubuntu 22.04 LTS Gen2 VM** (`Standard_B1s`) with password authentication disabled and Nginx installed and started via `cloud-init`

## Repository Structure

```text
.
├── app/
│   ├── index.html          # Static CloudOps frontend dashboard
│   └── assets/hero.jpg     # Hero image asset
├── terraform/
│   ├── main.tf             # Azure resource definitions
│   ├── variables.tf        # Inputs with CIDR & username validation
│   ├── outputs.tf          # resource_group_name, vm_public_ip, website_url
│   └── .terraform.lock.hcl
├── scripts/
│   └── deploy.sh           # Installs index.html into /var/www/html & restarts Nginx
├── Jenkinsfile             # 4-stage declarative Jenkins pipeline
├── deploy-azure.ps1/.bat   # End-to-end Windows automation (Azure login -> apply -> deploy)
├── run-pipeline.ps1/.bat   # Local pipeline simulation (HTML, artifact hash, terraform fmt/validate)
├── start-app.ps1/.bat      # Serves app/ locally on http://localhost:3000 via Python
└── report/project-report.md
```

## CI/CD Pipeline (`Jenkinsfile`)

Configured with `timestamps()` and `disableConcurrentBuilds()`:

1. **Checkout** — pulls the latest repository commit via `checkout scm`.
2. **Validate Website** — confirms `app/index.html` exists and contains valid HTML markup.
3. **Package** — copies `app/index.html` and `app/assets/` into `build/` and archives them with build fingerprinting.
4. **Deploy to Azure VM** — gated behind `DEPLOY_TO_AZURE == 'true'`; injects SSH credentials (`azure-vm-ssh-key`), transfers `app/index.html`, `app/assets/`, and `scripts/deploy.sh` via `scp`, and executes deployment remotely over `ssh`.

## Security Guardrails

- **No open SSH:** `terraform/variables.tf` validates `admin_ip_cidr` and rejects `0.0.0.0/0` during `terraform validate`.
- **Key-only access:** VM disables password authentication (`disable_password_authentication = true`) and requires an SSH public key.
- **Input validation:** `subscription_id` must be non-empty and `admin_username` is regex-constrained.
- **Secrets protection:** `.gitignore` excludes `terraform.tfvars`, `*.tfstate`, `*.tfplan`, `*.pem`, `*.key`, and SSH key files.
- **Safe pipeline gating:** The deploy stage only runs when `DEPLOY_TO_AZURE` is explicitly set to `true` and credentials are configured in Jenkins.

## Prerequisites

- Azure subscription and [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- Terraform `>= 1.5.0`
- Git and Jenkins (Linux agent with `git`, `grep`, `ssh`, `scp` for the `sh` steps)
- SSH key pair (RSA 4096-bit)

## Quick Start

### 1. Preview locally
```powershell
.\start-app.ps1
# Opens http://localhost:3000 (requires Python)
```

### 2. Run local pipeline checks
Validates `app/index.html`, packages and hashes the artifact (SHA-256), and runs `terraform fmt -check` and `terraform validate`:
```powershell
.\run-pipeline.ps1
```

### 3. Provision and deploy with Terraform (manual)
```bash
az login
az account show
```

Create `terraform/terraform.tfvars` (git-ignored):
```hcl
subscription_id     = "YOUR-AZURE-SUBSCRIPTION-ID"
admin_ip_cidr       = "YOUR-PUBLIC-IP/32"
ssh_public_key_path = "~/.ssh/id_rsa.pub"
```

Apply the infrastructure:
```bash
cd terraform
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

*(On Windows, `.\deploy-azure.ps1` automates Azure login verification, SSH key generation if missing, public IP `/32` detection, `terraform.tfvars` creation, `terraform apply`, and SCP/SSH deployment.)*

### 4. Configure Jenkins
1. Create a **Pipeline** job pointing to this repository and its `Jenkinsfile`.
2. Add an **SSH Username with private key** credential:
   - ID: `azure-vm-ssh-key`
   - Username: `azureuser` (or your `admin_username`)
   - Private key: contents of your private SSH key
3. Set job environment variables:
   - `AZURE_VM_HOST` = `vm_public_ip` output from Terraform
   - `DEPLOY_TO_AZURE` = `true` (after verifying SSH access)
4. Trigger via a secured GitHub webhook or **Poll SCM**.

### 5. Tear down resources
Avoid ongoing Azure charges after testing:
```bash
cd terraform
terraform destroy
```

## Scope & Next Steps

This repository serves an HTTP static frontend (`app/index.html`, a CloudOps dashboard UI) to demonstrate end-to-end IaC and CI/CD automation rather than a production-hardened application.

- [x] Copy `app/assets/` alongside `app/index.html` in `Jenkinsfile`, `deploy-azure.ps1`, `run-pipeline.ps1`, and `scripts/deploy.sh` so `assets/hero.jpg` is deployed to Nginx
- [ ] Add HTTPS/TLS termination (e.g., Let's Encrypt / reverse proxy) and remove public HTTP exposure where unnecessary
- [ ] Store Terraform state in a remote backend (Azure Storage) instead of local state
- [ ] Move the hardcoded example IP out of the summary output in `run-pipeline.ps1`
- [ ] Containerize the app with Docker for portable deployments beyond a single VM
