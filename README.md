# Infrastructure Automation with Terraform on AWS

## Architecture Diagram

![Architecture Diagram](diagrams/architecture-diagram.png)

## Architecture Overview

This project automates AWS infrastructure provisioning using Terraform (Infrastructure as Code).

### AWS Resources Created

- VPC (10.0.0.0/16)
- Public Subnet (10.0.1.0/24)
- Internet Gateway
- Route Table
- Route Table Association
- Security Group
- EC2 Instance
- S3 Bucket

### Architecture Flow

```text
Internet
    |
    v
Internet Gateway
    |
    v
VPC (10.0.0.0/16)
    |
    +----------------------+
    | Public Subnet        |
    | (10.0.1.0/24)        |
    +----------------------+
              |
              v
        EC2 Instance
              |
              v
       Security Group

S3 Bucket
```

## Tools Used

- Terraform
- AWS
- AWS CLI
- Git
- GitHub
- Ubuntu Linux

## Terraform Commands

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform validate
```

### Preview Changes

```bash
terraform plan
```

### Deploy Infrastructure

```bash
terraform apply
```

### Destroy Infrastructure

```bash
terraform destroy
```

## Project Structure

```text
terraform-aws-infrastructure-automation/
├── diagrams/
│   └── architecture-diagram.png
├── screenshots/
├── provider.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── README.md
└── .gitignore
```

## Screenshots

- Terraform Init
- Terraform Validate
- Terraform Plan
- Terraform Apply
- VPC
- Subnet
- Route Table
- Security Group
- EC2 Instance
- S3 Bucket

## Learning Outcomes

- Infrastructure as Code (IaC)
- AWS Networking Fundamentals
- Terraform Resource Management
- Git & GitHub Version Control
- Cloud Infrastructure Automation

## Author

Karthick K
