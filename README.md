# Day 21: Workflow for Deploying Infrastructure Code

Part of my 30 Day Terraform Challenge journey with AWS AI/ML UserGroup Kenya,
Meru HashiCorp User Group, and EveOps.

## What This Covers

This repository demonstrates the complete seven-step infrastructure code
deployment workflow with all infrastructure-specific safeguards: plan file
pinning, blast radius documentation, approval gates, state versioning, and
Sentinel policy-as-code enforcement.

## Project Structure
```bash
day21-terraform/
├── main.tf
├── .gitignore
├── sentinel/
│   └── require-instance-type.sentinel
└── .github/
└── workflows/
└── terraform-test.yml
```

## Prerequisites

AWS CLI installed and configured:
```bash
aws configure
```

Terraform 1.6 or higher installed:
```bash
terraform version
```

An existing S3 bucket and DynamoDB table for remote state. Update the
bucket name in the backend block before running anything.

## The Seven-Step Infrastructure Workflow

### Step 1: Version control

All Terraform code in Git. State file in S3 remote backend, never in Git.
Branch protection on main: no direct pushes, PR review required, status
checks must pass before merging.

### Step 2: Run locally and save the plan

Always save the plan before applying:
```bash
terraform init
terraform plan -var="cluster_name=your-cluster" -var="min_size=1" -var="max_size=1" -out=day21.tfplan
```

Review the plan output carefully. Count resources to be created, modified,
and destroyed. Any destructions require extra scrutiny.

### Step 3: Feature branch

```bash
git checkout -b add-cloudwatch-alarms-day21
# make your infrastructure change
git add .
git commit -m "Add CloudWatch CPU and unhealthy hosts alarms"
git push origin add-cloudwatch-alarms-day21
```

### Step 4: Pull request with blast radius documentation

Open a PR using this template:
***What this changes***
- Brief description of the infrastructure change.

***Terraform plan output***
- [paste full terraform plan output here]

***Resources affected***
- Created: X
- Modified: Y
- Destroyed: Z

***Blast radius***
- What breaks if this apply fails partway through?

***Rollback plan***
- How do you revert this if it causes an incident?

### Step 5: Automated tests

GitHub Actions runs on every PR automatically:
- terraform fmt --check
- terraform validate
- terraform test

All checks must pass before the PR is eligible for merge.

### Step 6: Merge and tag

```bash
git checkout main
git merge add-cloudwatch-alarms-day21
git tag -a "v1.4.0" -m "Add CloudWatch alarms for webserver cluster"
git push origin main --tags
```

### Step 7: Apply the saved plan

```bash
terraform apply day21.tfplan
```

Applying the saved plan file guarantees that exactly what was reviewed is
what gets applied. Never run terraform apply without a saved plan in
production.

Verify clean state immediately after:
```bash
terraform plan
```

Expected: No changes. Your infrastructure matches the configuration.

Always destroy when done:
```bash
terraform destroy
```

## Infrastructure-Specific Safeguards

### Plan file pinning

Save the plan and apply that exact file. Without this, infrastructure
could change between plan and apply:
```bash
terraform plan -out=reviewed.tfplan
terraform apply reviewed.tfplan
```

### State versioning

Verify S3 versioning is enabled and list available state versions:
```bash
aws s3api list-object-versions \
  --bucket your-state-bucket \
  --prefix day21/terraform.tfstate \
  --query "Versions[*].{VersionId:VersionId,LastModified:LastModified}" \
  --output table
```

### Blast radius documentation

Every PR touching shared infrastructure must document what other resources
depend on it and what breaks if the apply fails midway.

### Approval gates

Terraform Cloud mandatory apply approval is required for any plan that
shows resource destructions.

## Sentinel Policy

The sentinel policy enforces approved instance types on every plan:

```python
import "tfplan/v2" as tfplan

allowed_instance_types = [
  "t2.micro", "t2.small", "t2.medium",
  "t3.micro", "t3.small", "t3.medium"
]

main = rule {
  all tfplan.resource_changes as _, rc {
    rc.type is not "aws_instance" or
    rc.change.after.instance_type in allowed_instance_types
  }
}
```

Unlike terraform validate which checks syntax, Sentinel checks the actual
planned changes against business rules. A plan using m5.large would be
blocked before apply even if the configuration is syntactically valid.

## Author

Grace Zawadi — Software Engineer
[LinkedIn](https://www.linkedin.com/in/gracezawadi) | [Medium](https://medium.com/@gracezawadi24)

Day 21 of the 30 Day Terraform Challenge. Infrastructure deployment
workflow with plan files, approval gates, blast radius documentation,
and Sentinel policies. Deploying infrastructure code safely requires
discipline that goes well beyond what application deployments need.

#30DayTerraformChallenge #TerraformChallenge #Terraform #DevOps #IaC
#AWSUserGroupKenya #EveOps