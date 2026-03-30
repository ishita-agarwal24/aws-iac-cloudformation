# AWS S3 Infrastructure — IaC with CloudFormation & GitHub Actions

Automated provisioning of AWS S3 buckets using **Infrastructure as Code (IaC)** with AWS CloudFormation, deployed via a **GitHub Actions CI/CD pipeline**.

## Architecture

```
Push to main
     │
     ▼
GitHub Actions
     │
     ├── 1. Validate (cfn-lint + AWS validate-template)
     │
     ├── 2. Deploy Dev  → ishita-netision-portfolio-dev
     │
     └── 3. Deploy Prod → ishita-netision-portfolio-prod (manual trigger)
```

## What's Deployed

| Resource | Details |
|---|---|
| S3 Bucket | Versioning enabled, AES-256 encryption, public access blocked |
| Environments | `dev` and `prod` stacks via CloudFormation parameters |
| Region | `us-east-1` |

## Tech Stack

- **AWS CloudFormation** — Infrastructure as Code
- **GitHub Actions** — CI/CD pipeline
- **cfn-lint** — CloudFormation template linting
- **AWS CLI** — Deployment

## Pipeline Jobs

| Job | Trigger | What it does |
|---|---|---|
| `validate` | Every push/PR | Lints + validates CFN template |
| `deploy-dev` | Push to `main` | Deploys dev stack automatically |
| `deploy-prod` | Manual `workflow_dispatch` | Deploys prod stack with approval |

## Setup

### 1. GitHub Secrets Required

Go to **Settings → Secrets → Actions** and add:

| Secret | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` | Your IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | Your IAM user secret key |

### 2. Deploy

```bash
# Auto-deploys dev on push to main
git push origin main

# Manually trigger prod deployment
gh workflow run deploy.yml -f environment=prod
```

### 3. Verify

```bash
aws s3 ls | grep ishita-netision-portfolio
```
