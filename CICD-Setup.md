# CICD Setup

One-time setup for deploy on push to `dev` / `qa` / `main`.

## 1. AWS OIDC

[Configure OpenID Connect in AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services). Create IAM role with:

- **AdministratorAccess** — Easiest
- **Or** custom policy: CloudFormation, Lambda, API Gateway, S3, CloudFront, Cognito, Route 53, ACM, SES, IAM

Update `role-to-assume` in `.github/workflows/_deploy.yml` to match your role.

## 2. GitHub Secrets & Variables

**Settings > Secrets and variables > Actions**

### Repo secrets

| Secret | Description |
|--------|-------------|
| `AWS_ACCOUNT_ID` | AWS account ID |
| `HOSTED_ZONE_ID` | Route 53 hosted zone ID |
| `CERTIFICATE_ARN` | ACM cert ARN (us-east-1) |
| `SERVERLESS_ACCESS_KEY` | Serverless dashboard key |

### Repo variables

| Variable | Description |
|----------|-------------|
| `AWS_REGION` | e.g. us-east-1 |
| `APP_NAME` | Must match `custom.appName` in serverless.yml |
| `ENV` | dev \| qa \| prod |
| `DATABASE_PROVIDER` | mongoose \| sequelize |

### Per-environment secrets

Under each environment (`dev`, `qa`, `prod`):

| Secret | Description |
|--------|-------------|
| `DOMAIN_NAME` | Domain for this env |
| `DATABASE_URL` | DB connection string |
| `COGNITO_CLIENT_ID` | From AWS Console |
| `COGNITO_USER_POOL_ID` | From AWS Console |
| `COGNITO_ISSUER` | From AWS Console |
