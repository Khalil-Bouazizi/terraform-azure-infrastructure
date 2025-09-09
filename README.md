# Terraform Azure Infrastructure

This repository contains Terraform configuration files to provision and manage real infrastructure resources on Microsoft Azure. It automates the creation, update, and destruction of Azure resources such as virtual machines, networks, and storage using Infrastructure as Code (IaC) principles.

## Features
- Automated deployment of Azure resources using Terraform
- Modular and reusable configuration
- Easy resource destruction and cleanup

## Files Included
- `main.tf`: Main Terraform configuration file
- `variables.tf`: Input variables for customization
- `outputs.tf`: Output values after deployment
- `terraform.tfstate`: State file (should not be committed)
- `.terraform.lock.hcl`: Provider dependency lock file

## How to Use

### 1. Prerequisites
- Install [Terraform](https://www.terraform.io/downloads.html)
- Install [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
- Have an Azure account

### 2. Clone the Repository
```sh
git clone https://github.com/<your-username>/terraform-azure-infrastructure.git
cd terraform-azure-infrastructure
```

### 3. Authenticate with Azure
```sh
az login
```

### 4. Initialize Terraform
```sh
terraform init
```

### 5. Review and Customize Variables
Edit `variables.tf` as needed for your environment.

### 6. Plan the Deployment
```sh
terraform plan
```

### 7. Apply the Deployment
```sh
terraform apply
```
Confirm when prompted, or use `-auto-approve` to skip confirmation.

### 8. Destroy the Infrastructure
To remove all resources created by Terraform:
```sh
terraform destroy
```

## Best Practices
- Do not commit `terraform.tfstate` or `.terraform` directory; add them to `.gitignore`.
- Store sensitive variables in environment variables or use a secrets manager.

## .gitignore Example
```
terraform.tfstate
terraform.tfstate.backup
.terraform/
*.log
```
