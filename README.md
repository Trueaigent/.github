# TrueAigent Shared Workflows

Reusable GitHub Actions workflows for all TrueAigent projects.

## Setup

This repo should be published as `Trueaigent/.github` (GitHub org-level config repo).

```bash
gh repo create Trueaigent/.github --public --source=. --push
```

## Available Workflows

### deploy-lambda-dashboard.yml

Deploys a Lambda API + static dashboard (S3/CloudFront) following gitflow:
- `develop` → dev environment
- `release/**` or `hotfix/**` → prod environment

**Required inputs:**
- `project_name` — prefix for all AWS resources (e.g. `ecoedge`)
- `dev_account_id` — AWS account for dev
- `prod_account_id` — AWS account for prod

**Optional inputs:**
- `aws_region` (default: `af-south-1`)
- `node_version` (default: `22`)
- `lambda_function_suffix` (default: `tool-api`)
- `dashboard_package_path` (default: `packages/dashboard-ui`)
- `api_package_path` (default: `packages/tool-api`)
- `dev_cloudfront_distribution_id`
- `prod_cloudfront_distribution_id`
- `dev_api_url` / `prod_api_url`

**Required secrets (inherited from caller):**
- `API_KEY`

## Usage in a project

```yaml
# .github/workflows/deploy.yml
name: Deploy MyProject

on:
  push:
    branches: [develop, 'release/**', 'hotfix/**']
    paths: ['packages/**', 'libs/**']

jobs:
  deploy:
    uses: Trueaigent/.github/.github/workflows/deploy-lambda-dashboard.yml@main
    with:
      project_name: myproject
      dev_account_id: '123456789012'
      prod_account_id: '987654321098'
    secrets:
      API_KEY: ${{ secrets.MY_API_KEY }}
```

## Prerequisites per project

Each project's AWS accounts need:
1. IAM role `github-actions-app-deploy` with OIDC trust for GitHub Actions
2. Lambda function named `{project_name}-{env}-tool-api`
3. S3 bucket named `{project_name}-{env}-dashboard-{account_id}`
4. (Optional) CloudFront distribution for the dashboard bucket

See `docs/DEPLOYMENT-IAM-SETUP.md` in the ecoedge-monorepo for the IAM role setup.
