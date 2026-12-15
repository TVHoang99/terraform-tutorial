
# Terraform Project Structure

## Overview

This project uses a modular Terraform structure to manage infrastructure across multiple environments (Development, Staging, and Production).

The structure separates reusable infrastructure components, environment-specific configurations, provider settings, and backend configurations to make the project easier to maintain, scale, and manage.

## Project Structure

```text
my-terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── versions.tf
│
├── modules/
│   └── vpc/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── versions.tf
│
├── environments/
│   ├── dev/
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   ├── staging/
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   └── prod/
│       ├── terraform.tfvars
│       └── backend.tf
│
├── backend.tf
└── README.md
```

## File and Directory Explanation

### 1. Root Configuration

| File | Description |
|---|---|
| `main.tf` | Main configuration file. Defines and connects all infrastructure resources and reusable modules. |
| `variables.tf` | Declares input variables used throughout the Terraform configuration. |
| `outputs.tf` | Defines output values displayed after Terraform applies the infrastructure. |
| `providers.tf` | Configures Terraform providers, such as AWS, Azure, or Google Cloud. |
| `versions.tf` | Specifies the required Terraform version and provider versions. |

### 2. Modules Directory

**`modules/`**

Contains reusable Terraform modules for infrastructure components.

**`modules/vpc/`**

A reusable module responsible for creating and managing Virtual Private Cloud (VPC) infrastructure.

| File | Description |
|---|---|
| `main.tf` | Defines VPC resources such as VPC, subnets, route tables, and Internet Gateway. |
| `variables.tf` | Declares input variables required by the VPC module. |
| `outputs.tf` | Exports VPC-related values such as VPC ID and subnet IDs. |
| `versions.tf` | Specifies Terraform and provider version requirements for the module. |

Each module has its own configuration and can be reused across different environments.

### 3. Environments Directory

**`environments/`**

Contains environment-specific configurations.

Each environment has its own variable values and backend configuration.

#### Development (`dev/`)

Used for development and testing purposes.

| File | Description |
|---|---|
| `terraform.tfvars` | Contains variable values specific to the development environment. |
| `backend.tf` | Defines the backend configuration for storing development Terraform state. |

#### Staging (`staging/`)

Used for pre-production testing and validation.

| File | Description |
|---|---|
| `terraform.tfvars` | Contains variable values specific to the staging environment. |
| `backend.tf` | Defines the backend configuration for storing staging Terraform state. |

#### Production (`prod/`)

Used for deploying and managing production infrastructure.

| File | Description |
|---|---|
| `terraform.tfvars` | Contains variable values specific to the production environment. |
| `backend.tf` | Defines the backend configuration for storing production Terraform state. |

Each environment has its own variables (`.tfvars`) and backend configuration to ensure proper isolation between environments.

### 4. Backend Configuration

**`backend.tf`**

Defines the optional remote backend configuration for storing Terraform state files.

Remote state storage can use services such as:

- AWS S3
- Azure Blob Storage
- Google Cloud Storage

Using a remote backend helps manage state centrally and supports team collaboration.

### 5. Documentation

**`README.md`**

Contains project documentation, including:

- Project overview.
- Directory and file structure.
- Explanation of Terraform configurations.
- Environment descriptions.
- Deployment instructions.

## Environment Management

This project supports three separate environments:

| Environment | Purpose |
|---|---|
| `dev` | Development and experimentation. |
| `staging` | Pre-production testing and validation. |
| `prod` | Production infrastructure. |

Each environment maintains its own configuration to avoid unintended changes between environments.

## Benefits of This Structure

- **Modularity:** Reuse Terraform modules across multiple environments.
- **Scalability:** Easily add new infrastructure components.
- **Environment Isolation:** Separate configurations for Dev, Staging, and Production.
- **Maintainability:** Organize Terraform files by responsibility.
- **Collaboration:** Support team-based infrastructure management with remote state.

---

**Note:** Backend configurations and environment-specific settings should be carefully managed to prevent accidental changes to production infrastructure.
