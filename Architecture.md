# Architecture

## Stack

| Layer | Tech |
|-------|------|
| **Frontend** | React 19, TypeScript, Vite, Tailwind, shadcn/ui, Redux Toolkit, React Query, React Router |
| **Backend** | Node.js 22, Express, Serverless Framework |

## AWS Services

| Service | Purpose |
|---------|---------|
| Lambda | API handlers (auth, user, dev) |
| API Gateway (HTTP) | REST routing, CORS, Cognito JWT authorizer |
| S3 | Client bucket (React build), assets bucket |
| CloudFront | CDN, SSL, routes `/` and `/media/*` to S3, `/api/*` to API Gateway |
| Route 53 | DNS A record, SES DKIM CNAMEs |
| Cognito | User pools, auth, email verification |
| SES | Email identity for Cognito |
| ACM | SSL certs (manual, us-east-1) |
| CloudWatch Logs | Lambda logs (30 days) |
| IAM | Lambda execution role |

## Database

| ORM | Databases |
|-----|-----------|
| Sequelize | PostgreSQL, MySQL, MariaDB, SQLite, SQL Server, Snowflake, DB2 |
| Mongoose | MongoDB, Amazon DocumentDB |
