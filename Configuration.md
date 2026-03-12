# Configuration

## URLs to Change

| File | What to change |
|------|----------------|
| `client/src/data/app.ts` | baseUrl, repoUrl, contactEmail, supportEmail, privacyEmail, socialLinks |
| `postman/environments/Elytra QA.environment.yaml` | baseUrl |
| `postman/collections/Elytra API/.resources/definition.yaml` | baseUrl (match QA env) |
| `server/openapi.yaml` | servers[1].variables.domain.default |
| `client/conftest.py` | QA URL in comment; tests use BASE_URL / API_BASE_URL env vars |

## Server Environment Variables

Create `server/.env.dev`, `.env.qa`, `.env.prod` from `.env.example`.

| Variable | Description |
|----------|-------------|
| `AWS_ACCOUNT_ID` | AWS account ID |
| `HOSTED_ZONE_ID` | Route 53 hosted zone ID |
| `CERTIFICATE_ARN` | ACM cert ARN (us-east-1) |
| `SERVERLESS_ACCESS_KEY` | Serverless dashboard key |
| `AWS_REGION` | e.g. us-east-1 |
| `DOMAIN_NAME` | Your domain |
| `DATABASE_URL` | DB connection string |
| `ENV` | dev \| qa \| prod |
| `DATABASE_PROVIDER` | mongoose \| sequelize |
| `COGNITO_CLIENT_ID` | From AWS after first deploy |
| `COGNITO_USER_POOL_ID` | From AWS after first deploy |
| `COGNITO_ISSUER` | From AWS after first deploy |

**Note:** Cognito values are created on first deploy. Copy from AWS Console afterward.

## CICD Secrets & Variables

Full setup: [CICD-Setup](CICD-Setup). Summary:

**Repo secrets:** `AWS_ACCOUNT_ID`, `HOSTED_ZONE_ID`, `CERTIFICATE_ARN`, `SERVERLESS_ACCESS_KEY`  
**Repo variables:** `AWS_REGION`, `APP_NAME`, `ENV`, `DATABASE_PROVIDER`  
**Per-env secrets** (dev, qa, prod): `DOMAIN_NAME`, `DATABASE_URL`, `COGNITO_CLIENT_ID`, `COGNITO_USER_POOL_ID`, `COGNITO_ISSUER`
