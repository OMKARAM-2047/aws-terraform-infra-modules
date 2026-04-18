# aws-terraform-infra-modules

> Production-ready Terraform modules for AWS infrastructure — VPC, EC2, EKS, RDS, IAM with remote S3 backend and DynamoDB state locking. Supports multi-environment deployments (dev/staging/prod).

---

## 📁 Project Structure

```
aws-terraform-infra-modules/
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── ec2/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── eks/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── rds/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   ├── main.tf
│   │   └── terraform.tfvars
│   └── prod/
│       ├── main.tf
│       └── terraform.tfvars
├── backend.tf
└── README.md
```

---

## 🚀 Features

- **Remote State** — S3 backend with DynamoDB state locking to prevent concurrent modifications
- **Modular Design** — Each AWS service is a reusable, independently versioned module
- **Multi-Environment** — Separate tfvars for dev, staging, and prod with environment-specific sizing
- **Least Privilege IAM** — All IAM roles follow least-privilege principles
- **Cost Optimized** — EC2 uses Spot Instances for non-prod, Reserved for prod

---

## 🛠️ Modules

### VPC Module
Creates a production-ready VPC with public/private subnets, NAT Gateway, Internet Gateway, and route tables across multiple availability zones.

### EC2 Module
Launches EC2 instances with custom AMIs, security groups, user data scripts, and auto-scaling group configuration.

### EKS Module
Provisions an Amazon EKS cluster with managed node groups, IRSA (IAM Roles for Service Accounts), and cluster autoscaler support.

### RDS Module
Creates RDS instances (MySQL/PostgreSQL) with Multi-AZ, automated backups, parameter groups, and subnet groups.

---

## ⚙️ Usage

### 1. Configure Backend
```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "your-terraform-state-bucket"
    key            = "env/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-lock-table"
    encrypt        = true
  }
}
```

### 2. Deploy Dev Environment
```bash
cd environments/dev
terraform init
terraform plan -var-file="terraform.tfvars"
terraform apply -var-file="terraform.tfvars"
```

### 3. Use a Module
```hcl
module "vpc" {
  source             = "../../modules/vpc"
  vpc_cidr           = "10.0.0.0/16"
  environment        = "dev"
  availability_zones = ["ap-south-1a", "ap-south-1b"]
  private_subnets    = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets     = ["10.0.101.0/24", "10.0.102.0/24"]
}
```

---

## 📋 Prerequisites

- Terraform >= 1.5.0
- AWS CLI configured with appropriate credentials
- S3 bucket and DynamoDB table for remote state

---

## 👤 Author

**Lakshmi Narayana Gottipati**  
AWS DevOps Engineer | github.com/OMKARAM-2047

---

## 📄 License
MIT
