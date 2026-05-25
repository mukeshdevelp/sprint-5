# Terraform Wrapper Code CI/CD for Dev/QA Infrastructure


---


| Author | Created on | Version | Last updated by | Last edited on | Pre Reviewer | L0 Reviewer | L1 Reviewer | L2 Reviewer |
|--------|------------|---------|-----------------|----------------|--------------|-------------|-------------|-------------|
| Mukesh Sharma | 25-05-2026 | v1.0 | Mukesh Sharma | 25-05-2026 |  | aniruddh sir | faisal sir | ashwani sir |


---

## Table of Contents

1. [Introduction](#1-introduction)
2. [What is Terraform Wrapper Code?](#2-what-is-terraform-wrapper-code)
3. [Repository Structure](#3-repository-structure)
4. [Environment-Specific Deployments](#4-environment-specific-deployments)
5. [CI/CD Pipeline Stages](#5-cicd-pipeline-stages)
6. [Workflow Diagram](#6-workflow-diagram)
7. [Variables and Secrets Handling](#7-variables-and-secrets-handling)
8. [Conclusion](#8-conclusion)
9. [FAQ](#9-faq)
10. [Contact Information](#10-contact-information)
11. [References](#11-references)

---

## 1. Introduction

This document explains how **Terraform wrapper code** is used to deploy Dev and QA infrastructure through reusable modules, and how a **Jenkins CI/CD pipeline** automates the `init → validate → plan → apply/destroy` lifecycle. The OTMS project uses this approach across three stacks: **network**, **application (ASG)**, and **database**.

---

## 2. What is Terraform Wrapper Code?

Wrapper code is the **environment-specific configuration** (`envs/dev/`, `envs/qa/`) that calls shared Terraform **modules**. Modules contain the reusable resource definitions; wrapper code supplies environment-specific values (AMI IDs, CIDRs, instance types) and backend configuration.

| Layer | Purpose | Example Path |
|-------|---------|--------------|
| **Module** | Reusable resource definitions (VPC, ASG, DB, etc.) | `modules/application/` |
| **Wrapper** | Calls modules with env-specific variables and backend config | `envs/dev/`, `envs/qa/` |

This separation means the same module code provisions both Dev and QA — only the `.tfvars` and `backend.tf` differ.

---

## 3. Repository Structure

```
repo/
├── envs/
│   ├── dev/
│   │   ├── backend.tf          # S3 backend (dev bucket + dev state key)
│   │   ├── main.tf             # Calls module with dev variables
│   │   ├── provider.tf         # AWS provider + region
│   │   ├── terraform.tfvars    # Dev-specific values (AMI, CIDR, etc.)
│   │   ├── variables.tf        # Variable declarations
│   │   └── versions.tf         # Provider version constraints
│   └── qa/
│       ├── backend.tf          # S3 backend (qa bucket + qa state key)
│       ├── main.tf             # Same module, qa variables
│       ├── terraform.tfvars    # QA-specific values
│       └── ...
├── modules/
│   └── <stack>/                # Reusable module (e.g. application/, networking/, db/)
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── Jenkinsfile                 # CI/CD pipeline definition
```

---

## 4. Environment-Specific Deployments

Each environment has its own **S3 backend** and **tfvars** so Dev and QA state files are fully isolated.

| Item | Dev | QA |
|------|-----|----|
| **S3 Bucket** | `otms-dev-state-sprint-05` | `otms-qa-state-sprint-05` |
| **State Key** | `env/dev/application/application.tfstate` | `env/qa/application/application.tfstate` |
| **AMI** | `ami-091138d0f0d41ff90` | `ami-01647feecdff76596` |
| **Instance Type** | `t3.micro` | `t3.micro` |

To deploy a specific environment, `cd` into its `envs/<env>` directory and run Terraform — the pipeline handles this automatically.

---

## 5. CI/CD Pipeline Stages

The Jenkins pipeline accepts an **ACTION** parameter (`plan`, `apply`, or `destroy`) and runs inside the target environment directory.

| Stage | Command | Runs When |
|-------|---------|-----------|
| **Checkout** | `checkout scm` | Always |
| **Init** | `terraform init -reconfigure` | Always |
| **Validate** | `terraform validate` | Always |
| **Plan** | `terraform plan` | ACTION = `plan` |
| **Apply** | `terraform apply -auto-approve` | ACTION = `apply` |
| **Destroy** | `terraform destroy -auto-approve` | ACTION = `destroy` |

`init` configures the S3 backend and downloads providers. `validate` catches syntax errors before plan. `plan` and `apply`/`destroy` are mutually exclusive based on the selected action.

---

## 6. Workflow Diagram

```
 Developer                 Jenkins                        AWS
 ────────                 ───────                        ───
    │                        │                             │
    │  Push / trigger build  │                             │
    │───────────────────────►│                             │
    │                        │                             │
    │                  ┌─────┴──────┐                      │
    │                  │  Checkout  │                      │
    │                  └─────┬──────┘                      │
    │                        │                             │
    │                  ┌─────┴──────┐   read backend.tf    │
    │                  │ tf init    │─────────────────────►│ S3 state bucket
    │                  └─────┬──────┘                      │
    │                        │                             │
    │                  ┌─────┴──────┐                      │
    │                  │ tf validate│                      │
    │                  └─────┬──────┘                      │
    │                        │                             │
    │                  ┌─────┴──────┐   read current state │
    │                  │ tf plan    │─────────────────────►│ S3 + DynamoDB lock
    │                  └─────┬──────┘                      │
    │                        │                             │
    │              (if ACTION = apply)                     │
    │                  ┌─────┴──────┐   create/update      │
    │                  │ tf apply   │─────────────────────►│ VPC, ASG, ALB, DB...
    │                  └─────┬──────┘   write state back   │
    │                        │─────────────────────────────►│ S3 state bucket
    │                        │                             │
    │  ◄── Pipeline result ──│                             │
    │                        │                             │
```

---

## 7. Variables and Secrets Handling

| Type | How It Is Managed | Example |
|------|-------------------|---------|
| **Non-sensitive variables** | Stored in `terraform.tfvars` committed to the repo. | `region`, `instance_type`, `vpc_cidr` |
| **AMI IDs** | Set per-environment in `terraform.tfvars`. | `frontend_ami = "ami-091138d0f0d41ff90"` |
| **AWS credentials** | Injected by Jenkins via IAM instance profile or credentials plugin — **never** in code. | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` |
| **State locking** | DynamoDB table referenced in `backend.tf`. | `dynamodb_table = "terraform-lock-sprint-05"` |
| **Sensitive outputs** (e.g. SSH keys) | Written to AWS SSM Parameter Store as `SecureString`. | `private_key_ssm_path` |

> **Rule:** No secrets (AWS keys, passwords, private keys) are committed to the repository. Credentials flow through Jenkins credential bindings or IAM roles.

---

## 8. Conclusion

Terraform wrapper code provides a clean separation between **reusable modules** and **environment-specific configuration**, making it straightforward to deploy identical infrastructure across Dev and QA. The Jenkins pipeline automates `init → validate → plan → apply` with a parameterised action choice, while state is stored remotely in S3 with DynamoDB locking. Secrets remain outside the codebase — AWS credentials come from Jenkins, and sensitive outputs go to SSM.

---

## 9. FAQ

- **Why separate `envs/dev` and `envs/qa` instead of using workspaces?**
  Separate directories give each environment its own `backend.tf` and `terraform.tfvars`, making state isolation explicit and reducing the risk of accidentally applying to the wrong environment.

- **Can I add a new environment (e.g. staging)?**
  Copy an existing `envs/dev` directory, update the S3 bucket/key in `backend.tf` and values in `terraform.tfvars`, and create a corresponding Jenkins job.

- **How does state locking work?**
  Terraform acquires a lock in the DynamoDB table before `plan` or `apply`. If another run is in progress, the new run waits or fails, preventing concurrent state corruption.

---

## 10. Contact Information

| Name | Email Address |
|------|----------------|
| Mukesh kumar Sharma | msmukeshkumarsharma95@gmail.com |

---

## 11. References

| Link | Description |
|------|-------------|
| [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3) | S3 + DynamoDB state backend configuration. |
| [Terraform Modules](https://developer.hashicorp.com/terraform/language/modules) | Module structure and best practices. |
| [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/) | Declarative pipeline reference. |

---
