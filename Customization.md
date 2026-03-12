# Customization

## Frontend

| File | What to change |
|------|----------------|
| `client/src/data/app.ts` | name, repoUrl, baseUrl, contactEmail, supportEmail, privacyEmail, socialLinks |
| `client/public/favicon-light.svg`, `favicon-dark.svg` | Favicon (paths in `client/src/data/favicon.ts`) |
| `client/src/data/assets.ts` | Logo and assets |
| `client/src/data/defaultMetadata.ts` | Title, description |

## Backend

**`server/serverless.yml`:**

- `org` — Serverless Framework org
- `custom.appName` — Service name, stack name, Cognito pool name
- `custom.appDisplayName` — Human-readable name in emails

## Sync

When changing `appName` in serverless.yml, set GitHub variable `APP_NAME` to match (CICD uses it). Keep `app.name` in `app.ts` aligned.
